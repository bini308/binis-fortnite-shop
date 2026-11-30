"""
Bini's Fortnite Shop - Discord bot
==================================
A simple, single-file Discord bot with:
  - Per-member V-Bucks balances (stored in SQLite)
  - Gift requests with Approve / Reject / Mark as delivered buttons
  - Admin-only commands, checked on the server side
  - Full transaction history and action log

Run with:  python bot.py
"""

import logging
import os
import sqlite3
from contextlib import contextmanager
from typing import Optional

import discord
from discord import app_commands
from dotenv import load_dotenv

load_dotenv()

# ---------------------------------------------------------------------------
# Settings. Secrets come from environment variables, never from this file.
# ---------------------------------------------------------------------------
DISCORD_TOKEN = os.getenv("DISCORD_TOKEN", "").strip()
GIFT_REQUESTS_CHANNEL_ID = os.getenv("GIFT_REQUESTS_CHANNEL_ID", "").strip()
STOCK_CHANNEL_ID = os.getenv("STOCK_CHANNEL_ID", "").strip()  # channel where stock changes are posted
GUILD_ID = os.getenv("GUILD_ID", "").strip()  # optional: makes slash commands appear instantly
DATABASE_PATH = os.getenv("DATABASE_PATH", "data/bot_data.db").strip()

MAX_AMOUNT = 1_000_000_000
MAX_OPEN_REQUESTS_PER_USER = 5
HISTORY_LIMIT = 15
DISCORD_TEXT_LIMIT = 1900  # Discord messages max out at 2000 characters

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
log = logging.getLogger("fortnite-shop")

if not DISCORD_TOKEN:
    raise SystemExit("DISCORD_TOKEN is missing. Add it to your environment variables or .env file.")
if GIFT_REQUESTS_CHANNEL_ID and not GIFT_REQUESTS_CHANNEL_ID.isdigit():
    raise SystemExit("GIFT_REQUESTS_CHANNEL_ID must contain only numbers (the channel ID).")
if GUILD_ID and not GUILD_ID.isdigit():
    raise SystemExit("GUILD_ID must contain only numbers (the server ID).")
if STOCK_CHANNEL_ID and not STOCK_CHANNEL_ID.isdigit():
    raise SystemExit("STOCK_CHANNEL_ID must contain only numbers (the channel ID).")

# ---------------------------------------------------------------------------
# Database (SQLite)
# ---------------------------------------------------------------------------
SCHEMA = """
CREATE TABLE IF NOT EXISTS users (
    user_id     INTEGER PRIMARY KEY,
    username    TEXT NOT NULL,
    balance     INTEGER NOT NULL DEFAULT 0 CHECK (balance >= 0),
    updated_at  TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS transactions (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id       INTEGER NOT NULL,
    amount        INTEGER NOT NULL,
    balance_after INTEGER NOT NULL,
    kind          TEXT NOT NULL,
    reference     TEXT NOT NULL DEFAULT '',
    actor_id      INTEGER NOT NULL,
    created_at    TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Safety net: a gift request can only ever be charged once.
CREATE UNIQUE INDEX IF NOT EXISTS idx_one_charge_per_request
    ON transactions (reference) WHERE kind = 'gift_charge';

CREATE TABLE IF NOT EXISTS gift_requests (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id     INTEGER NOT NULL,
    username    TEXT NOT NULL,
    item        TEXT NOT NULL,
    status      TEXT NOT NULL CHECK (status IN ('pending','approved','rejected','delivered','cancelled')),
    price       INTEGER,
    charged     INTEGER NOT NULL DEFAULT 0 CHECK (charged IN (0, 1)),
    channel_id  INTEGER,
    message_id  INTEGER,
    decided_by  INTEGER,
    created_at  TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS request_events (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    request_id  INTEGER NOT NULL REFERENCES gift_requests (id),
    action      TEXT NOT NULL,
    actor_id    INTEGER NOT NULL,
    details     TEXT NOT NULL DEFAULT '',
    created_at  TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- The shop's V-Bucks stock. Always exactly one row (id = 1).
CREATE TABLE IF NOT EXISTS stock (
    id          INTEGER PRIMARY KEY CHECK (id = 1),
    amount      INTEGER NOT NULL DEFAULT 0 CHECK (amount >= 0),
    updated_at  TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);
INSERT OR IGNORE INTO stock (id, amount) VALUES (1, 0);

-- Every change to the stock is kept here forever.
CREATE TABLE IF NOT EXISTS stock_events (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    delta        INTEGER NOT NULL,
    stock_after  INTEGER NOT NULL,
    kind         TEXT NOT NULL,
    reason       TEXT NOT NULL DEFAULT '',
    actor_id     INTEGER NOT NULL,
    created_at   TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);
"""


def init_db():
    """Create the database file and tables if they do not exist yet."""
    folder = os.path.dirname(DATABASE_PATH)
    if folder:
        os.makedirs(folder, exist_ok=True)
    conn = sqlite3.connect(DATABASE_PATH, timeout=10)
    try:
        conn.execute("PRAGMA journal_mode=WAL")
        conn.executescript(SCHEMA)
        conn.commit()
    finally:
        conn.close()
    log.info("Database ready at %s", DATABASE_PATH)


@contextmanager
def db():
    """
    Open a database connection inside a transaction.
    Everything inside the 'with' block either fully saves or fully rolls back.
    """
    conn = sqlite3.connect(DATABASE_PATH, timeout=10, isolation_level=None)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA foreign_keys = ON")
    conn.execute("BEGIN IMMEDIATE")
    try:
        yield conn
        conn.execute("COMMIT")
    except BaseException:
        conn.execute("ROLLBACK")
        raise
    finally:
        conn.close()


class ShopError(Exception):
    """An error with a friendly message that is safe to show to the user."""


# ---------------------------------------------------------------------------
# Balance helpers
# ---------------------------------------------------------------------------
def ensure_user(conn, user_id: int, name: str):
    conn.execute(
        "INSERT OR IGNORE INTO users (user_id, username, balance) VALUES (?, ?, 0)",
        (user_id, name),
    )
    conn.execute("UPDATE users SET username = ? WHERE user_id = ?", (name, user_id))


def get_balance(conn, user_id: int) -> int:
    row = conn.execute("SELECT balance FROM users WHERE user_id = ?", (user_id,)).fetchone()
    return row["balance"] if row else 0


def change_balance(conn, user_id, name, delta, kind, actor_id, reference="") -> int:
    """
    Change a balance by a positive or negative amount and record it in history.
    Raises ShopError (and changes nothing) if the balance would go below zero.
    """
    ensure_user(conn, user_id, name)
    cur = conn.execute(
        "UPDATE users SET balance = balance + ?, updated_at = CURRENT_TIMESTAMP "
        "WHERE user_id = ? AND balance + ? >= 0",
        (delta, user_id, delta),
    )
    if cur.rowcount != 1:
        current = get_balance(conn, user_id)
        raise ShopError(f"Not enough V-Bucks. This member only has {current:,}.")
    new_balance = get_balance(conn, user_id)
    conn.execute(
        "INSERT INTO transactions (user_id, amount, balance_after, kind, reference, actor_id) "
        "VALUES (?, ?, ?, ?, ?, ?)",
        (user_id, delta, new_balance, kind, reference, actor_id),
    )
    return new_balance


# ---------------------------------------------------------------------------
# Stock helpers
# ---------------------------------------------------------------------------
def get_stock(conn) -> int:
    row = conn.execute("SELECT amount FROM stock WHERE id = 1").fetchone()
    return row["amount"] if row else 0


def change_stock(conn, delta: int, kind: str, actor_id: int, reason: str = "") -> int:
    """
    Change the stock by a positive or negative amount and record it in the stock history.
    Raises ShopError (and changes nothing) if the stock would go below zero.
    """
    cur = conn.execute(
        "UPDATE stock SET amount = amount + ?, updated_at = CURRENT_TIMESTAMP "
        "WHERE id = 1 AND amount + ? >= 0",
        (delta, delta),
    )
    if cur.rowcount != 1:
        current = get_stock(conn)
        raise ShopError(f"Not enough V-Bucks in stock. Only {current:,} left.")
    new_amount = get_stock(conn)
    conn.execute(
        "INSERT INTO stock_events (delta, stock_after, kind, reason, actor_id) "
        "VALUES (?, ?, ?, ?, ?)",
        (delta, new_amount, kind, reason, actor_id),
    )
    return new_amount


def get_stock_history(conn, limit: int):
    return conn.execute(
        "SELECT * FROM stock_events ORDER BY id DESC LIMIT ?", (limit,)
    ).fetchall()


def format_stock_history(rows) -> str:
    if not rows:
        return "No stock changes yet."
    lines = []
    for r in rows:
        sign = "+" if r["delta"] >= 0 else "-"
        reason = f" - {r['reason']}" if r["reason"] else ""
        lines.append(
            f"`{r['created_at']}` **{sign}{abs(r['delta']):,}** "
            f"-> stock {r['stock_after']:,} ({r['kind']}{reason})"
        )
    return "\n".join(lines)


def get_history(conn, user_id: int, limit: int):
    return conn.execute(
        "SELECT * FROM transactions WHERE user_id = ? ORDER BY id DESC LIMIT ?",
        (user_id, limit),
    ).fetchall()


def format_history(rows) -> str:
    if not rows:
        return "No transactions yet."
    lines = []
    for r in rows:
        sign = "+" if r["amount"] >= 0 else "-"
        lines.append(
            f"`{r['created_at']}` **{sign}{abs(r['amount']):,}** "
            f"-> balance {r['balance_after']:,} ({r['kind']})"
        )
    return "\n".join(lines)


# ---------------------------------------------------------------------------
# Gift request helpers
# ---------------------------------------------------------------------------
def get_request(conn, request_id: int):
    row = conn.execute("SELECT * FROM gift_requests WHERE id = ?", (request_id,)).fetchone()
    if row is None:
        raise ShopError(f"Request #{request_id} does not exist.")
    return row


def log_event(conn, request_id: int, action: str, actor_id: int, details: str = ""):
    conn.execute(
        "INSERT INTO request_events (request_id, action, actor_id, details) VALUES (?, ?, ?, ?)",
        (request_id, action, actor_id, details),
    )


def move_request(conn, request_id, allowed_from, new_status, actor_id, details=""):
    """Change a request's status, but only if it is currently one of the allowed statuses."""
    placeholders = ", ".join("?" for _ in allowed_from)
    cur = conn.execute(
        f"UPDATE gift_requests SET status = ?, decided_by = ?, updated_at = CURRENT_TIMESTAMP "
        f"WHERE id = ? AND status IN ({placeholders})",
        (new_status, actor_id, request_id, *allowed_from),
    )
    if cur.rowcount != 1:
        raise ShopError("This request can no longer be changed.")
    log_event(conn, request_id, new_status, actor_id, details)


def approve_request(conn, request_id: int, price: int, actor_id: int):
    """Approve a pending request and store the agreed price. Does NOT charge anything."""
    cur = conn.execute(
        "UPDATE gift_requests SET status = 'approved', price = ?, decided_by = ?, "
        "updated_at = CURRENT_TIMESTAMP WHERE id = ? AND status = 'pending'",
        (price, actor_id, request_id),
    )
    if cur.rowcount != 1:
        raise ShopError("Only pending requests can be approved.")
    log_event(conn, request_id, "approved", actor_id, f"agreed price {price}")


def deliver_request(conn, request_id: int, actor_id: int):
    """
    Mark an approved request as delivered, charge the member the agreed price,
    and take the same amount out of the shop stock.
    All of it happens in one transaction: if the stock is too low, nothing changes.
    The 'charged' flag plus a unique index make it impossible to charge twice.
    Returns (price, new_stock_amount).
    """
    req = get_request(conn, request_id)
    if req["status"] != "approved":
        raise ShopError("Only approved requests can be marked as delivered.")
    if req["charged"]:
        raise ShopError("This request was already charged.")

    price = req["price"] or 0
    new_stock = get_stock(conn)
    if price > 0:
        change_balance(
            conn, req["user_id"], req["username"], -price,
            "gift_charge", actor_id, f"request:{request_id}",
        )
        new_stock = change_stock(
            conn, -price, "gift_delivered", actor_id, f"request #{request_id} ({req['item']})",
        )

    cur = conn.execute(
        "UPDATE gift_requests SET status = 'delivered', charged = 1, decided_by = ?, "
        "updated_at = CURRENT_TIMESTAMP WHERE id = ? AND status = 'approved' AND charged = 0",
        (actor_id, request_id),
    )
    if cur.rowcount != 1:
        raise ShopError("Could not complete delivery. Please try again.")
    log_event(conn, request_id, "delivered", actor_id, f"charged {price}")
    return price, new_stock


# ---------------------------------------------------------------------------
# Input and permission helpers
# ---------------------------------------------------------------------------
def parse_amount(text: str, minimum: int = 1) -> int:
    cleaned = text.strip().replace(",", "").replace(" ", "")
    if not cleaned.isdigit():
        raise ShopError("Please enter a whole number, for example 1500.")
    value = int(cleaned)
    if value < minimum or value > MAX_AMOUNT:
        raise ShopError(f"The amount must be between {minimum:,} and {MAX_AMOUNT:,}.")
    return value


def clean_item(text: str) -> str:
    item = " ".join(text.split())  # collapse extra spaces and line breaks
    if len(item) < 2 or len(item) > 100:
        raise ShopError("The gift name must be between 2 and 100 characters.")
    if not item.isprintable():
        raise ShopError("The gift name contains characters that are not allowed.")
    return item


def clip(text: str) -> str:
    """Keep messages under Discord's length limit."""
    if len(text) <= DISCORD_TEXT_LIMIT:
        return text
    return text[:DISCORD_TEXT_LIMIT] + "\n..."


def is_admin(interaction: discord.Interaction) -> bool:
    """Server-side check. Hiding a command is NOT security, so we always check here."""
    user = interaction.user
    return isinstance(user, discord.Member) and user.guild_permissions.administrator


async def deny_non_admin(interaction: discord.Interaction):
    await interaction.response.send_message(
        "Only server administrators can use this.", ephemeral=True
    )


async def notify_user(user_id: int, text: str):
    """Try to send a private message. Ignore failures (for example, DMs turned off)."""
    try:
        user = await bot.fetch_user(user_id)
        await user.send(text)
    except discord.HTTPException:
        log.info("Could not send a DM to user %s", user_id)


async def get_gift_channel():
    if not GIFT_REQUESTS_CHANNEL_ID:
        return None
    channel_id = int(GIFT_REQUESTS_CHANNEL_ID)
    try:
        return bot.get_channel(channel_id) or await bot.fetch_channel(channel_id)
    except discord.HTTPException:
        log.error("Could not find the gift requests channel %s", channel_id)
        return None


async def post_stock_update(title: str, delta: int, new_amount: int, reason: str, actor_name: str):
    """Post one stock change to the #stock channel. Never raises, so it cannot undo a saved change."""
    if not STOCK_CHANNEL_ID:
        log.warning("STOCK_CHANNEL_ID is not set, so the stock change was not posted.")
        return
    try:
        channel_id = int(STOCK_CHANNEL_ID)
        channel = bot.get_channel(channel_id) or await bot.fetch_channel(channel_id)
        if delta >= 0:
            color = discord.Color.green()
            change_text = f"+{delta:,}"
        else:
            color = discord.Color.red()
            change_text = f"-{abs(delta):,}"
        embed = discord.Embed(title=title, color=color)
        embed.add_field(name="Change", value=f"{change_text} V-Bucks", inline=True)
        embed.add_field(name="Stock now", value=f"{new_amount:,} V-Bucks", inline=True)
        embed.add_field(name="By", value=discord.utils.escape_markdown(actor_name), inline=True)
        if reason:
            embed.add_field(name="Reason", value=discord.utils.escape_markdown(reason)[:1000], inline=False)
        if new_amount == 0:
            embed.add_field(name="Warning", value="The stock is now EMPTY.", inline=False)
        embed.set_footer(text=f"{discord.utils.utcnow().strftime('%Y-%m-%d %H:%M')} UTC")
        await channel.send(embed=embed, allowed_mentions=discord.AllowedMentions.none())
    except (discord.HTTPException, ValueError):
        log.error("Could not post the stock update to channel %s", STOCK_CHANNEL_ID)


# ---------------------------------------------------------------------------
# Gift request embeds and buttons
# ---------------------------------------------------------------------------
STATUS_INFO = {
    "pending": ("Pending", discord.Color.gold()),
    "approved": ("Approved, waiting for delivery", discord.Color.blue()),
    "delivered": ("Delivered", discord.Color.green()),
    "rejected": ("Rejected", discord.Color.red()),
    "cancelled": ("Cancelled", discord.Color.dark_grey()),
}

BUTTON_STYLES = {
    "approve": ("Approve", discord.ButtonStyle.success),
    "reject": ("Reject", discord.ButtonStyle.danger),
    "deliver": ("Mark as delivered", discord.ButtonStyle.primary),
}


def build_request_embed(req, balance: int) -> discord.Embed:
    label, color = STATUS_INFO[req["status"]]
    embed = discord.Embed(title=f"Gift Request #{req['id']}", color=color)
    embed.add_field(
        name="User",
        value=f"<@{req['user_id']}> ({discord.utils.escape_markdown(req['username'])})",
        inline=False,
    )
    embed.add_field(
        name="Requested gift",
        value=discord.utils.escape_markdown(req["item"]),
        inline=False,
    )
    embed.add_field(name="Current balance", value=f"{balance:,} V-Bucks", inline=True)
    embed.add_field(name="Status", value=label, inline=True)
    embed.add_field(name="Request ID", value=str(req["id"]), inline=True)
    if req["price"] is not None:
        embed.add_field(name="Agreed price", value=f"{req['price']:,} V-Bucks", inline=True)
    embed.set_footer(text=f"Submitted {req['created_at']} (UTC)")
    return embed


def build_request_view(req) -> discord.ui.View:
    """Buttons only show the actions that make sense for the current status."""
    view = discord.ui.View(timeout=None)
    if req["status"] == "pending":
        view.add_item(GiftRequestButton("approve", req["id"]))
        view.add_item(GiftRequestButton("reject", req["id"]))
    elif req["status"] == "approved":
        view.add_item(GiftRequestButton("deliver", req["id"]))
        view.add_item(GiftRequestButton("reject", req["id"]))
    return view


async def refresh_request_message(request_id: int):
    """Update the embed in the #gift-requests channel so it shows the latest status."""
    with db() as conn:
        req = get_request(conn, request_id)
        balance = get_balance(conn, req["user_id"])
    if not req["channel_id"] or not req["message_id"]:
        return
    try:
        channel = bot.get_channel(req["channel_id"]) or await bot.fetch_channel(req["channel_id"])
        message = channel.get_partial_message(req["message_id"])
        await message.edit(embed=build_request_embed(req, balance), view=build_request_view(req))
    except discord.HTTPException:
        log.warning("Could not refresh the embed for request #%s", request_id)


class ApprovalModal(discord.ui.Modal, title="Approve gift request"):
    agreed_price = discord.ui.TextInput(
        label="Agreed price (V-Bucks)",
        placeholder="Example: 1500  (use 0 for a free gift)",
        max_length=10,
    )

    def __init__(self, request_id: int):
        super().__init__()
        self.request_id = request_id

    async def on_submit(self, interaction: discord.Interaction):
        if not is_admin(interaction):
            return await deny_non_admin(interaction)
        try:
            price = parse_amount(self.agreed_price.value, minimum=0)
            with db() as conn:
                approve_request(conn, self.request_id, price, interaction.user.id)
        except ShopError as e:
            await interaction.response.send_message(str(e), ephemeral=True)
            return
        await interaction.response.send_message(
            f"Request #{self.request_id} approved for {price:,} V-Bucks. "
            f"Nothing is charged until you press 'Mark as delivered'.",
            ephemeral=True,
        )
        await refresh_request_message(self.request_id)


class GiftRequestButton(
    discord.ui.DynamicItem[discord.ui.Button],
    template=r"gift:(?P<action>approve|reject|deliver):(?P<request_id>\d+)",
):
    """
    Buttons that keep working after the bot restarts.
    The request ID is stored inside the button's custom_id.
    """

    def __init__(self, action: str, request_id: int):
        label, style = BUTTON_STYLES[action]
        self.action = action
        self.request_id = request_id
        super().__init__(
            discord.ui.Button(
                label=label,
                style=style,
                custom_id=f"gift:{action}:{request_id}",
            )
        )

    @classmethod
    async def from_custom_id(cls, interaction, item, match):
        return cls(match["action"], int(match["request_id"]))

    async def callback(self, interaction: discord.Interaction):
        # Server-side permission check on every click.
        if not is_admin(interaction):
            return await deny_non_admin(interaction)

        request_id = self.request_id
        actor_id = interaction.user.id

        if self.action == "approve":
            try:
                with db() as conn:
                    req = get_request(conn, request_id)
                if req["status"] != "pending":
                    raise ShopError("Only pending requests can be approved.")
            except ShopError as e:
                await interaction.response.send_message(str(e), ephemeral=True)
                return
            # Ask the admin for the agreed price; the modal handles the rest.
            await interaction.response.send_modal(ApprovalModal(request_id))
            return

        try:
            if self.action == "reject":
                with db() as conn:
                    move_request(conn, request_id, ("pending", "approved"), "rejected", actor_id, "rejected by admin")
                    req = get_request(conn, request_id)
                message = f"Request #{request_id} rejected. Nothing was charged."
                dm_text = f"Your gift request #{request_id} ({req['item']}) was rejected. You were not charged."
                dm_user_id = req["user_id"]
            else:  # deliver
                with db() as conn:
                    price, new_stock = deliver_request(conn, request_id, actor_id)
                    req = get_request(conn, request_id)
                message = f"Request #{request_id} marked as delivered. {price:,} V-Bucks were charged."
                dm_text = f"Your gift request #{request_id} ({req['item']}) has been delivered. Enjoy!"
                dm_user_id = req["user_id"]
        except ShopError as e:
            await interaction.response.send_message(str(e), ephemeral=True)
            return

        # Answer the admin first (Discord needs a reply within 3 seconds), then update things.
        await interaction.response.send_message(message, ephemeral=True)
        await refresh_request_message(request_id)
        await notify_user(dm_user_id, dm_text)
        if self.action == "deliver" and price > 0:
            await post_stock_update(
                title="Stock used for a gift",
                delta=-price,
                new_amount=new_stock,
                reason=f"Request #{request_id}: {req['item']}",
                actor_name=interaction.user.display_name,
            )


# ---------------------------------------------------------------------------
# Bot setup
# ---------------------------------------------------------------------------
class ShopBot(discord.Client):
    def __init__(self):
        super().__init__(intents=discord.Intents.default())
        self.tree = app_commands.CommandTree(self)

    async def setup_hook(self):
        # Register the button handler so old buttons keep working after restarts.
        self.add_dynamic_items(GiftRequestButton)

        # Sync slash commands. With GUILD_ID set, they appear almost instantly.
        # Without it, global sync can take up to about an hour.
        if GUILD_ID:
            guild = discord.Object(id=int(GUILD_ID))
            self.tree.copy_global_to(guild=guild)
            synced = await self.tree.sync(guild=guild)
        else:
            synced = await self.tree.sync()
        log.info("Synced %d slash commands", len(synced))

    async def on_ready(self):
        log.info("Logged in as %s (ID %s)", self.user, self.user.id)


bot = ShopBot()


@bot.tree.error
async def on_app_command_error(interaction: discord.Interaction, error: app_commands.AppCommandError):
    log.error("Slash command error: %s", error, exc_info=error)
    message = "Something went wrong. Please try again, or ask an admin to check the bot logs."
    if interaction.response.is_done():
        await interaction.followup.send(message, ephemeral=True)
    else:
        await interaction.response.send_message(message, ephemeral=True)


# ---------------------------------------------------------------------------
# Member commands
# ---------------------------------------------------------------------------
@bot.tree.command(name="balance", description="Show a V-Bucks balance")
@app_commands.guild_only()
@app_commands.describe(user="Member to check (admins only)")
async def balance_command(interaction: discord.Interaction, user: Optional[discord.Member] = None):
    target = user or interaction.user
    if user is not None and user.id != interaction.user.id and not is_admin(interaction):
        return await deny_non_admin(interaction)
    with db() as conn:
        amount = get_balance(conn, target.id)
    await interaction.response.send_message(
        f"**{target.display_name}** has **{amount:,} V-Bucks**.", ephemeral=True
    )


@bot.tree.command(name="history", description="Show your V-Bucks transaction history")
@app_commands.guild_only()
async def history_command(interaction: discord.Interaction):
    with db() as conn:
        rows = get_history(conn, interaction.user.id, HISTORY_LIMIT)
    await interaction.response.send_message(
        clip(f"**Your last {HISTORY_LIMIT} transactions**\n{format_history(rows)}"),
        ephemeral=True,
    )


@bot.tree.command(name="redeem", description="Request a Fortnite gift")
@app_commands.guild_only()
@app_commands.describe(item="The Fortnite item you want, for example: Renegade Raider skin")
async def redeem_command(interaction: discord.Interaction, item: app_commands.Range[str, 2, 100]):
    await interaction.response.defer(ephemeral=True)

    channel = await get_gift_channel()
    if channel is None:
        await interaction.followup.send(
            "The gift request channel is not set up yet. Please ask an admin.", ephemeral=True
        )
        return

    try:
        cleaned = clean_item(item)
        with db() as conn:
            open_count = conn.execute(
                "SELECT COUNT(*) FROM gift_requests WHERE user_id = ? AND status IN ('pending', 'approved')",
                (interaction.user.id,),
            ).fetchone()[0]
            if open_count >= MAX_OPEN_REQUESTS_PER_USER:
                raise ShopError(
                    f"You already have {open_count} open requests. "
                    f"Wait for them to finish or use /cancelrequest."
                )
            ensure_user(conn, interaction.user.id, interaction.user.display_name)
            cur = conn.execute(
                "INSERT INTO gift_requests (user_id, username, item, status, channel_id) "
                "VALUES (?, ?, ?, 'pending', ?)",
                (interaction.user.id, interaction.user.display_name, cleaned, channel.id),
            )
            request_id = cur.lastrowid
            log_event(conn, request_id, "submitted", interaction.user.id, cleaned)
            req = get_request(conn, request_id)
            balance = get_balance(conn, interaction.user.id)
    except ShopError as e:
        await interaction.followup.send(str(e), ephemeral=True)
        return

    try:
        message = await channel.send(
            embed=build_request_embed(req, balance),
            view=build_request_view(req),
            allowed_mentions=discord.AllowedMentions.none(),
        )
    except discord.HTTPException:
        with db() as conn:
            move_request(conn, request_id, ("pending",), "cancelled", interaction.user.id, "could not post to channel")
        await interaction.followup.send(
            "Your request could not be sent right now. Please try again later.", ephemeral=True
        )
        return

    with db() as conn:
        conn.execute("UPDATE gift_requests SET message_id = ? WHERE id = ?", (message.id, request_id))

    await interaction.followup.send(
        f"Request **#{request_id}** for **{cleaned}** has been submitted. "
        f"Your balance is **{balance:,} V-Bucks**. "
        f"Nothing is charged until an admin confirms delivery.",
        ephemeral=True,
    )


@bot.tree.command(name="cancelrequest", description="Cancel one of your gift requests")
@app_commands.guild_only()
@app_commands.describe(request_id="The request number from your confirmation")
async def cancelrequest_command(interaction: discord.Interaction, request_id: app_commands.Range[int, 1, 2147483647]):
    try:
        with db() as conn:
            req = get_request(conn, request_id)
            if req["user_id"] != interaction.user.id:
                raise ShopError("You can only cancel your own requests.")
            move_request(conn, request_id, ("pending", "approved"), "cancelled", interaction.user.id, "cancelled by user")
    except ShopError as e:
        await interaction.response.send_message(str(e), ephemeral=True)
        return
    await interaction.response.send_message(
        f"Request #{request_id} cancelled. You were not charged.", ephemeral=True
    )
    await refresh_request_message(request_id)


# ---------------------------------------------------------------------------
# Admin: balance management  (/balanceadmin add | remove | set)
# ---------------------------------------------------------------------------
balanceadmin_group = app_commands.Group(
    name="balanceadmin",
    description="Admins only: change member V-Bucks balances",
    guild_only=True,
    default_permissions=discord.Permissions(administrator=True),
)


async def admin_change_balance(interaction, user: discord.Member, action: str, amount: int):
    try:
        with db() as conn:
            if action == "add":
                new_balance = change_balance(conn, user.id, user.display_name, amount, "admin_add", interaction.user.id, "admin command")
            elif action == "remove":
                new_balance = change_balance(conn, user.id, user.display_name, -amount, "admin_remove", interaction.user.id, "admin command")
            else:  # set
                old_balance = get_balance(conn, user.id)
                new_balance = change_balance(
                    conn, user.id, user.display_name, amount - old_balance,
                    "admin_set", interaction.user.id, f"set from {old_balance} to {amount}",
                )
    except ShopError as e:
        await interaction.response.send_message(str(e), ephemeral=True)
        return
    await interaction.response.send_message(
        f"Done. **{user.display_name}** now has **{new_balance:,} V-Bucks**.", ephemeral=True
    )


@balanceadmin_group.command(name="add", description="Add V-Bucks to a member")
@app_commands.describe(user="Member to change", amount="How many V-Bucks to add")
async def balanceadmin_add(interaction: discord.Interaction, user: discord.Member, amount: app_commands.Range[int, 1, MAX_AMOUNT]):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    await admin_change_balance(interaction, user, "add", amount)


@balanceadmin_group.command(name="remove", description="Remove V-Bucks from a member")
@app_commands.describe(user="Member to change", amount="How many V-Bucks to remove")
async def balanceadmin_remove(interaction: discord.Interaction, user: discord.Member, amount: app_commands.Range[int, 1, MAX_AMOUNT]):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    await admin_change_balance(interaction, user, "remove", amount)


@balanceadmin_group.command(name="set", description="Set a member's balance to an exact amount")
@app_commands.describe(user="Member to change", amount="The exact new balance")
async def balanceadmin_set(interaction: discord.Interaction, user: discord.Member, amount: app_commands.Range[int, 0, MAX_AMOUNT]):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    await admin_change_balance(interaction, user, "set", amount)


bot.tree.add_command(balanceadmin_group)


# ---------------------------------------------------------------------------
# Admin panel  (/admin pending | history | stats)
# ---------------------------------------------------------------------------
admin_group = app_commands.Group(
    name="admin",
    description="Admins only: shop panel",
    guild_only=True,
    default_permissions=discord.Permissions(administrator=True),
)


@admin_group.command(name="pending", description="List pending gift requests")
async def admin_pending(interaction: discord.Interaction):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    with db() as conn:
        rows = conn.execute(
            "SELECT id, username, item, created_at FROM gift_requests "
            "WHERE status = 'pending' ORDER BY id LIMIT 20"
        ).fetchall()
    if not rows:
        text = "No pending requests."
    else:
        lines = [
            f"**#{r['id']}** {discord.utils.escape_markdown(r['username'])} - "
            f"{discord.utils.escape_markdown(r['item'])} (`{r['created_at']}`)"
            for r in rows
        ]
        text = "**Pending gift requests (up to 20)**\n" + "\n".join(lines)
    await interaction.response.send_message(clip(text), ephemeral=True)


@admin_group.command(name="history", description="Show a member's transaction history")
@app_commands.describe(user="Member whose history you want to see")
async def admin_history(interaction: discord.Interaction, user: discord.Member):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    with db() as conn:
        rows = get_history(conn, user.id, HISTORY_LIMIT)
    await interaction.response.send_message(
        clip(f"**Transaction history for {user.display_name}**\n{format_history(rows)}"),
        ephemeral=True,
    )


@admin_group.command(name="stats", description="Show shop statistics")
async def admin_stats(interaction: discord.Interaction):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    with db() as conn:
        counts = {
            r["status"]: r["n"]
            for r in conn.execute("SELECT status, COUNT(*) AS n FROM gift_requests GROUP BY status")
        }
        users = conn.execute(
            "SELECT COUNT(*) AS n, COALESCE(SUM(balance), 0) AS total FROM users"
        ).fetchone()
        spent = conn.execute(
            "SELECT COALESCE(SUM(-amount), 0) AS total FROM transactions WHERE kind = 'gift_charge'"
        ).fetchone()["total"]

    text = (
        "**Shop statistics**\n"
        f"Members with a balance record: {users['n']:,}\n"
        f"Total V-Bucks held by members: {users['total']:,}\n"
        f"Total V-Bucks spent on gifts: {spent:,}\n\n"
        "**Gift requests**\n"
        f"Pending: {counts.get('pending', 0)}\n"
        f"Approved (waiting for delivery): {counts.get('approved', 0)}\n"
        f"Delivered: {counts.get('delivered', 0)}\n"
        f"Rejected: {counts.get('rejected', 0)}\n"
        f"Cancelled: {counts.get('cancelled', 0)}"
    )
    await interaction.response.send_message(text, ephemeral=True)


bot.tree.add_command(admin_group)


# ---------------------------------------------------------------------------
# Stock: everyone can view, only admins can change (/stock, /stockhistory, /stockadmin)
# ---------------------------------------------------------------------------
@bot.tree.command(name="stock", description="Show how many V-Bucks the shop has in stock")
@app_commands.guild_only()
async def stock_command(interaction: discord.Interaction):
    with db() as conn:
        amount = get_stock(conn)
    await interaction.response.send_message(
        f"The shop has **{amount:,} V-Bucks** in stock.", ephemeral=True
    )


@bot.tree.command(name="stockhistory", description="Admins only: show the stock change history")
@app_commands.guild_only()
async def stockhistory_command(interaction: discord.Interaction):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    with db() as conn:
        rows = get_stock_history(conn, HISTORY_LIMIT)
    await interaction.response.send_message(
        clip(f"**Last {HISTORY_LIMIT} stock changes**\n{format_stock_history(rows)}"),
        ephemeral=True,
    )


stockadmin_group = app_commands.Group(
    name="stockadmin",
    description="Admins only: change the V-Bucks stock",
    guild_only=True,
    default_permissions=discord.Permissions(administrator=True),
)


async def admin_change_stock(interaction, action: str, amount: int, reason: str):
    title_map = {"add": "Stock added", "remove": "Stock removed", "set": "Stock set"}
    try:
        with db() as conn:
            if action == "add":
                delta = amount
            elif action == "remove":
                delta = -amount
            else:  # set
                delta = amount - get_stock(conn)
            if delta == 0:
                raise ShopError(f"The stock is already {amount:,}. Nothing changed.")
            new_amount = change_stock(conn, delta, f"admin_{action}", interaction.user.id, reason)
    except ShopError as e:
        await interaction.response.send_message(str(e), ephemeral=True)
        return

    await interaction.response.send_message(
        f"Done. The stock is now **{new_amount:,} V-Bucks**.", ephemeral=True
    )
    await post_stock_update(
        title=title_map[action],
        delta=delta,
        new_amount=new_amount,
        reason=reason,
        actor_name=interaction.user.display_name,
    )


@stockadmin_group.command(name="add", description="Add V-Bucks to the stock (restock)")
@app_commands.describe(amount="How many V-Bucks to add", reason="Optional note, for example: restock from Epic")
async def stockadmin_add(interaction: discord.Interaction, amount: app_commands.Range[int, 1, MAX_AMOUNT], reason: app_commands.Range[str, 0, 200] = ""):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    await admin_change_stock(interaction, "add", amount, reason.strip())


@stockadmin_group.command(name="remove", description="Remove V-Bucks from the stock")
@app_commands.describe(amount="How many V-Bucks to remove", reason="Optional note, for example: manual correction")
async def stockadmin_remove(interaction: discord.Interaction, amount: app_commands.Range[int, 1, MAX_AMOUNT], reason: app_commands.Range[str, 0, 200] = ""):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    await admin_change_stock(interaction, "remove", amount, reason.strip())


@stockadmin_group.command(name="set", description="Set the stock to an exact amount")
@app_commands.describe(amount="The exact new stock amount", reason="Optional note, for example: stock count")
async def stockadmin_set(interaction: discord.Interaction, amount: app_commands.Range[int, 0, MAX_AMOUNT], reason: app_commands.Range[str, 0, 200] = ""):
    if not is_admin(interaction):
        return await deny_non_admin(interaction)
    await admin_change_stock(interaction, "set", amount, reason.strip())


bot.tree.add_command(stockadmin_group)


# ---------------------------------------------------------------------------
# Start the bot
# ---------------------------------------------------------------------------
if __name__ == "__main__":
    init_db()
    bot.run(DISCORD_TOKEN, log_handler=None)
