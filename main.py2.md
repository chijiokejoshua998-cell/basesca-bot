import os

from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup

from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, ContextTypes, CallbackQueryHandler, filters



TOKEN = os.getenv("TELEGRAM\_BOT\_TOKEN")



TWITTER\_1 = "https://x.com/basescan\_ai"

TWITTER\_2 = "https://x.com/update003"



async def start(update: Update, context: ContextTypes.DEFAULT\_TYPE):

&nbsp;   keyboard = \[

&nbsp;       \[InlineKeyboardButton("Follow @BaseScan", url=TWITTER\_1)],

&nbsp;       \[InlineKeyboardButton("Follow Main Account", url=TWITTER\_2)],

&nbsp;       \[InlineKeyboardButton("✅ I Followed", callback\_data="followed")]

&nbsp;   ]

&nbsp;   reply\_markup = InlineKeyboardMarkup(keyboard)

&nbsp;   await update.message.reply\_text(

&nbsp;       "🚀 Welcome to BaseScan AI\\n\\n"

&nbsp;       "Before using this bot, you must:\\n"

&nbsp;       "1️⃣ Follow both Twitter accounts\\n"

&nbsp;       "2️⃣ Click 'I Followed'\\n\\n"

&nbsp;       "After that, scanning will unlock 🔓",

&nbsp;       reply\_markup=reply\_markup

&nbsp;   )



async def followed\_callback(update: Update, context: ContextTypes.DEFAULT\_TYPE):

&nbsp;   query = update.callback\_query

&nbsp;   await query.answer()

&nbsp;   context.user\_data\["approved"] = True

&nbsp;   await query.edit\_message\_text(

&nbsp;       "✅ Access Granted!\\n\\n"

&nbsp;       "Now send a Base token contract address (0x...) to scan."

&nbsp;   )



async def scan\_token(update: Update, context: ContextTypes.DEFAULT\_TYPE):

&nbsp;   if not context.user\_data.get("approved"):

&nbsp;       await update.message.reply\_text("❌ You must follow both Twitter accounts first.")

&nbsp;       return

&nbsp;   text = update.message.text.strip()

&nbsp;   if not text.startswith("0x"):

&nbsp;       await update.message.reply\_text("❌ Please send a valid Base contract address.")

&nbsp;       return

&nbsp;   await update.message.reply\_text(

&nbsp;       f"🔍 Scanning token:\\n{text}\\n\\n"

&nbsp;       "💰 Market Cap: Coming soon...\\n"

&nbsp;       "💧 Liquidity: Coming soon...\\n"

&nbsp;       "📊 Volume: Coming soon...\\n\\n"

&nbsp;       "🧠 AI Verdict: Safe / Risky (soon)"

&nbsp;   )



def main():

&nbsp;   app = ApplicationBuilder().token(TOKEN).build()

&nbsp;   app.add\_handler(CommandHandler("start", start))

&nbsp;   app.add\_handler(CallbackQueryHandler(followed\_callback, pattern="followed"))

&nbsp;   app.add\_handler(MessageHandler(filters.TEXT \& ~filters.COMMAND, scan\_token))

&nbsp;   print("Bot is running...")

&nbsp;   app.run\_polling()



if name == "main":

&nbsp;   main()

