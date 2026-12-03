
from flask import Flask, request, render_template_string
import math

app = Flask(__name__)

PAGE = """
<!DOCTYPE html>
<html>
<head>
<title>Nisarkhan AI</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body { background:#101827; color:white; font-family:Arial;
text-align:center; padding:25px; }
.card { background:#1e293b; padding:22px; border-radius:15px;
max-width:450px; margin:auto; }
textarea { width:95%; height:110px; padding:10px;
border-radius:8px; }
button { background:#16a34a; color:white; padding:13px 25px;
border:0; border-radius:8px; margin-top:15px; }
.result { font-size:25px; font-weight:bold; margin:20px; }
</style>
</head>
<body>
<h1>⚡ NISARKHAN AI</h1>
<p>M1 Market Analysis System</p>
<div class="card">
<h3>Enter recent closing prices</h3>
<form method="POST">
<textarea name="prices" placeholder="Example: 100,101,100.5,102,103"></textarea>
<br><button type="submit">ANALYZE MARKET</button>
</form>
{% if result %}
<div class="result">{{ result }}</div>
<p>{{ explanation }}</p>
{% endif %}
<p>Educational analysis only. Not a guaranteed trading signal.</p>
</div>
</body>
</html>
"""

@app.route("/", methods=["GET", "POST"])
def home():
    result = None
    explanation = ""

    if request.method == "POST":
        try:
            prices = [
                float(x.strip())
                for x in request.form["prices"].split(",")
                if x.strip()
            ]

            if len(prices) < 15 or any(
                not math.isfinite(x) or x <= 0 for x in prices
            ):
                raise ValueError()

            recent = prices[-15:]
            fast = sum(recent[-5:]) / 5
            slow = sum(recent[-13:]) / 13

            changes = [
                recent[i] - recent[i - 1]
                for i in range(1, len(recent))
            ]

            gains = sum(x for x in changes if x > 0)
            losses = -sum(x for x in changes if x < 0)

            if losses == 0:
                rsi = 100 if gains > 0 else 50
            else:
                rs = (gains / 13) / (losses / 13)
                rsi = 100 - (100 / (1 + rs))

            if fast > slow and rsi > 50 and rsi < 70:
                result = "BULLISH TREND 🟢"
                explanation = "Short-term upward momentum. Wait for confirmation."
            elif fast < slow and rsi < 50 and rsi > 30:
                result = "BEARISH TREND 🔴"
                explanation = "Short-term downward momentum. Wait for confirmation."
            else:
                result = "NEUTRAL ⚪"
                explanation = "No clear trend. Avoid forcing a trade."

            explanation += f" RSI: {rsi:.1f}. This is trend analysis, not a next-candle prediction."

        except (ValueError, TypeError):
            result = "INVALID DATA"
            explanation = "Enter at least 15 positive closing prices separated by commas."

    return render_template_string(
        PAGE, result=result, explanation=explanation
    )

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
