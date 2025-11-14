import discord
from discord.ext import commands
import google.generativeai as genai

# -------------------------------
# CONFIGURA TU API KEY DE GEMINI
# -------------------------------
genai.configure(api_key="TU_API_KEY")

# Inicializa el modelo (puedes usar gemini-1.5-flash o gemini-2.0)
model = genai.GenerativeModel("gemini-2.5-flash")

# -------------------------------
# CONFIGURA TU BOT DE DISCORD
# -------------------------------
intents = discord.Intents.default()
intents.message_content = True

def dividir_mensaje(texto, limite=2000):
    return [texto[i:i+limite] for i in range(0, len(texto), limite)]


bot = commands.Bot(command_prefix="$", intents=intents)

@bot.event
async def on_ready():
    print(f"Iniciado como {bot.user}")

# -------------------------------
# COMANDO PARA LLAMAR A LA IA
# -------------------------------
@bot.command()
async def ai(ctx, *, mensaje):
    try:
        respuesta = model.generate_content(mensaje)
        texto = respuesta.text

        partes = dividir_mensaje(texto)

        for parte in partes:
            await ctx.send(parte)

    except Exception as e:
        await ctx.send(f"Error: {e}")


# -------------------------------
# INICIA EL BOT
# -------------------------------
bot.run("TU_TOKEN_DE_DISCORD")
