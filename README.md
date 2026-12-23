# Hashtags to YouTube tags

[Project website](https://hashtag-youtubetags.onrender.com/)

Paste `#Java #SpringBoot #REST` into the form and submit it to get `Java,SpringBoot,REST`. Copy the result into a tags field. Everything runs in a small Python and Flask app with an HTML form and CSS.

## Run locally

Use Python 3.10 or 3.11. Pin Werkzeug alongside the older Flask version in `requirements.txt`.

```sh
git clone https://github.com/afreenpoly/Hashtag-to-Youtube-Tag.git
cd Hashtag-to-Youtube-Tag
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt "Werkzeug==2.2.3"
python app.py
```

Open [the converter](http://127.0.0.1:5000/). On Windows, create the environment with `py -m venv .venv` and activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`.

## Conversion rules

[POST /submit](app.py) splits the `txt` field on whitespace, removes every `#` character and joins the pieces with commas. Plain words and duplicates stay in the output. A multiword phrase becomes separate tags. The app does not connect to a YouTube account or upload anything.
