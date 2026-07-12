```
import os
import sqlite3
import time
import discord
from discord.ext import tasks, commands

conn = sqlite3.connect('bot_rep.db')
cursor = conn.cursor()
cursor.execute('''
    CREATE TABLE IF NOT EXISTS servers (
        guild_id TEXT PRIMARY KEY, 
        guild_name TEXT, 
        rep INTEGER DEFAULT 0
    )
''')
cursor.execute('''
    CREATE TABLE IF NOT EXISTS cooldowns (
        user_id TEXT, 
        guild_id TEXT, 
        last_vote REAL, 
        PRIMARY KEY (user_id, guild_id)
    )
''')
conn.commit()
conn.close()

class ReputationBot(commands.Bot):
    def __init__(self):
        intents = discord.Intents.all()
        super().__init__(command_prefix="!", intents=intents)
        self.db = sqlite3.connect('bot_rep.db', check_same_thread=False)
        self.cursor = self.db.cursor()

    async def setup_hook(self):
        self.update_status.start()
        await self.tree.sync()
        print("Slash commands synced globally!")

    async def close(self):
        self.db.close()
        await super().close()

    @tasks.loop(minutes=5)
    async def update_status(self):
        self.cursor.execute("SELECT SUM(rep) FROM servers")
        total_rep = self.cursor.fetchone()[0] or 0
        status_text = f"/viel | Total Rep: {total_rep} | /sth to join"
        await self.change_presence(activity=discord.Game(name=status_text))

    @update_status.before_loop
    async def before_update_status(self):
        await self.wait_until_ready()

bot = ReputationBot()

@bot.event
async def on_ready():
    print(f"Logged in successfully as {bot.user}")

@bot.tree.command(name="sth", description="Register this server into the bot system.")
async def sth(interaction: discord.Interaction):
    guild_id = str(interaction.guild_id)
    guild_name = interaction.guild.name

    try:
        bot.cursor.execute(
            "INSERT INTO servers (guild_id, guild_name, rep) VALUES (?, ?, 0)", 
            (guild_id, guild_name)
        )
        bot.db.commit()
        await interaction.response.send_message(f" **{guild_name}** successfully registered!", ephemeral=True)
    except sqlite3.IntegrityError:
        await interaction.response.send_message(" This server is already registered.", ephemeral=True)

@bot.tree.command(name="viel", description="Give reputation to this server.")
async def viel(interaction: discord.Interaction):
    guild_id = str(interaction.guild_id)
    user_id = str(interaction.user.id)
    current_time = time.time()
    cooldown_time = 86400  

    bot.cursor.execute("SELECT guild_id FROM servers WHERE guild_id = ?", (guild_id,))
    if not bot.cursor.fetchone():
        await interaction.response.send_message(" This server is not registered yet. Use `/sth` first.", ephemeral=True)
        return        

    bot.cursor.execute("SELECT last_vote FROM cooldowns WHERE user_id = ? AND guild_id = ?", (user_id, guild_id))
    row = bot.cursor.fetchone()
    
    if row and (current_time - row[0] < cooldown_time):
        hours_left = int((cooldown_time - (current_time - row[0])) // 3600)
        await interaction.response.send_message(f" Cooldown! You can vote again in {hours_left} hours.", ephemeral=True)
        return       

    bot.cursor.execute("UPDATE servers SET rep = rep + 1 WHERE guild_id = ?", (guild_id,))
    bot.cursor.execute(
        "INSERT OR REPLACE INTO cooldowns (user_id, guild_id, last_vote) VALUES (?, ?, ?)", 
        (user_id, guild_id, current_time)
    )
    bot.db.commit()
    await interaction.response.send_message(f" You gave +1 reputation to **{interaction.guild.name}**!")
@bot.tree.command(name="sync", description="Force refresh and sync all slash commands.")
async def sync(interaction: discord.Interaction):
    # Provera da li komandu koristi vlasnik bota (opciono, ali bezbedno)
    await bot.tree.sync()
    await interaction.response.send_message(" All slash commands have been successfully refreshed!", ephemeral=True)
@bot.tree.command(name="top", description="Show the top registered servers by reputation.")
async def top(interaction: discord.Interaction):
    bot.cursor.execute("SELECT guild_name, rep FROM servers ORDER BY rep DESC LIMIT 10")
    rows = bot.cursor.fetchall()
    
    if not rows:
        await interaction.response.send_message(" No servers registered in the system yet.", ephemeral=True)
        return

    leaderboard = " **Top Servers by Reputation** \n\n"
    for index, row in enumerate(rows, start=1):
        leaderboard += f"{index}. **{row[0]}** — {row[1]} rep\n"
        
    await interaction.response.send_message(leaderboard)

bot.run('Discord bot token')```

