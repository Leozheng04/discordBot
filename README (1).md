# My Discord Bot 🎲

I built this bot in Python for my Discord server. It turns our inside jokes into chat replies, sends GIFs, and plays music while we hang out in voice chat. Mention Aaron and the bot replies with an Eren Yeager GIF. Type `!hug @friend` and it sends a random hug message and GIF.

[![One of the anime hug GIFs used by the bot](https://media1.tenor.com/m/7GTjT4Z2V6YAAAAd/anime-hug.gif)](https://tenor.com/view/anime-hug-gif-26637494)

## Commands

| Try it | What happens |
| --- | --- |
| `!eightball` | Get a random yes-or-no-style answer. |
| `!rolldice` | Roll a six-sided die. |
| `!hug @friend` | Give someone a hug with a GIF. |
| `!roast @friend` | Send a random roast to the person you mention. |
| `!play <url>` | Play audio from a supported media link. Join a voice channel first. |
| `!pause` / `!resume` | Pause or resume the current track. |
| `!stop` | Stop playback and disconnect the bot. |

The bot also posts a message in `#general` when someone joins or leaves the server.

## Run it locally

1. Install Python and FFmpeg. Make sure the `ffmpeg` command works in your terminal.
2. Install the Python packages with `python3 -m pip install "discord.py[voice]" python-dotenv yt-dlp`.
3. In the [Discord Developer Portal](https://discord.com/developers/applications), enable **Message Content Intent** and **Server Members Intent** for your bot. Invite it to your server with **View Channels**, **Send Messages**, **Embed Links**, **Connect**, and **Speak** permissions.
4. Create a `.env` file next to your script with `DISCORD_TOKEN=your_bot_token`. Add `.env` to `.gitignore` before committing.
5. Run `python3 bot.py`, replacing `bot.py` with your script’s filename.

## Custom commands

To add an inside joke, edit the keyword replies in `on_message`. To change the hug reactions, add a Tenor link to the GIF list in `hug`.

One way to extend this project is to connect a command to a custom API. For example, a new `!quote` command could fetch `GET /quote` from your API and send the returned `text` field to Discord. Define the command above `bot.run(...)` and keep any API key in `.env`.
