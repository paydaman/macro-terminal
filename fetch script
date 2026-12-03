"""Fetch public FRED series and write data/macro.json for the showcase page.

Runs on GitHub Actions on a schedule. Standard library only. Public data only:
no signals, thresholds or model output are computed here.
"""
import csv
import io
import json
import sys
import time
import urllib.request
from datetime import date, datetime, timedelta, timezone
from pathlib import Path

START = (date.today() - timedelta(days=365 * 3 + 30)).isoformat()
OUT = Path(__file__).resolve().parent.parent / "data" / "macro.json"
URL = "https://fred.stlouisfed.org/graph/fredgraph.csv?id={sid}&cosd={start}"

SERIES = ["WALCL", "WTREGEN", "RRPONTSYD", "DGS2", "T10Y2Y", "CPIAUCSL", "T10YIE",
          "BAMLH0A0HYM2", "DTWEXBGS", "DCOILWTICO", "SP500"]


def fetch(sid, start=START, opener=None):
    """Return a list of (date_str, float) for one FRED series."""
    url = URL.format(sid=sid, start=start)
    last = None
    for attempt in range(3):
        try:
            req = urllib.request.Request(url, headers={"User-Agent": "payton-macro-terminal/1.0"})
            with (opener or urllib.request.urlopen)(req, timeout=60) as r:
                text = r.read().decode("utf-8")
            return parse(text)
        except Exception as e:  # network hiccup: retry
            last = e
            time.sleep(5 * (attempt + 1))
    raise RuntimeError(f"{sid}: {last}")


def parse(text):
    rows = list(csv.reader(io.StringIO(text)))
    out = []
    for row in rows[1:]:
        if len(row) < 2:
            continue
        try:
            out.append((row[0], float(row[1])))
        except ValueError:  # "." or blank = no value that day
            continue
    return out


def weekly(points):
    """Keep the last value of each ISO week, to keep the file small."""
    by_week = {}
    for d, v in points:
        y, w, _ = date.fromisoformat(d).isocalendar()
        by_week[(y, w)] = (d, v)
    return [by_week[k] for k in sorted(by_week)]


def asof(points, d):
    """Latest value on or before date d (points sorted by date)."""
    val = None
    for pd, pv in points:
        if pd <= d:
            val = pv
        else:
            break
    return val


def net_liquidity(walcl, tga, rrp):
    """Fed balance sheet minus Treasury cash minus reverse repo, in $ trillions, weekly."""
    out = []
    for d, w in walcl:  # WALCL and WTREGEN are millions; RRPONTSYD is billions
        t, r = asof(tga, d), asof(rrp, d)
        if t is None or r is None:
            continue
        out.append((d, round((w - t - r * 1000) / 1e6, 3)))
    return out


def yoy(points):
    """Year-over-year % change of a monthly series."""
    m = {d[:7]: v for d, v in points}
    out = []
    for d, v in points:
        prev = m.get(f"{int(d[:4]) - 1}{d[4:7]}")
        if prev:
            out.append((d, round((v / prev - 1) * 100, 2)))
    return out


def build(raw):
    s = {k: v for k, v in raw.items()}
    charts = [
        {"id": "liq", "group": "Liquidity", "title": "Fed net liquidity", "unit": "$T",
         "note": "Balance sheet minus Treasury cash and reverse repo",
         "series": [{"name": "Net liquidity", "points": net_liquidity(s["WALCL"], s["WTREGEN"], s["RRPONTSYD"])}]},
        {"id": "rates", "group": "Rates and policy", "title": "2-year yield and the 10y minus 2y curve", "unit": "%",
         "note": "Daily, shown weekly",
         "series": [{"name": "2-year", "points": weekly(s["DGS2"])},
                    {"name": "10y minus 2y", "points": weekly(s["T10Y2Y"])}]},
        {"id": "infl", "group": "Inflation", "title": "CPI inflation and 10-year breakeven", "unit": "%",
         "note": "CPI year over year (monthly); breakeven from TIPS (daily, shown weekly)",
         "series": [{"name": "CPI y/y", "points": yoy(s["CPIAUCSL"])},
                    {"name": "10y breakeven", "points": weekly(s["T10YIE"])}]},
        {"id": "credit", "group": "Credit", "title": "High-yield credit spread", "unit": "%",
         "note": "ICE BofA US High Yield option-adjusted spread",
         "series": [{"name": "HY spread", "points": weekly(s["BAMLH0A0HYM2"])}]},
        {"id": "fx", "group": "Currencies and commodities", "title": "U.S. dollar and WTI oil", "unit": "index / $",
         "note": "Broad trade-weighted dollar index and WTI crude, each scaled to its own range",
         "series": [{"name": "Dollar index", "points": weekly(s["DTWEXBGS"])},
                    {"name": "WTI oil", "points": weekly(s["DCOILWTICO"])}], "scaleEach": True},
        {"id": "spx", "group": "Equities", "title": "S&P 500", "unit": "index",
         "note": "Daily close, shown weekly",
         "series": [{"name": "S&P 500", "points": weekly(s["SP500"])}]},
    ]
    for c in charts:
        for se in c["series"]:
            se["points"] = [[d, v] for d, v in se["points"]]
    return {"updated": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%MZ"), "source": "FRED, Federal Reserve Bank of St. Louis", "charts": charts}


def main():
    raw, failed = {}, []
    for sid in SERIES:
        try:
            raw[sid] = fetch(sid)
            print(f"{sid}: {len(raw[sid])} points")
        except Exception as e:
            failed.append(sid)
            print(f"FAILED {e}", file=sys.stderr)
    if failed:
        # keep the last good file rather than publish a half-empty page
        print(f"Keeping previous data; failed: {failed}", file=sys.stderr)
        sys.exit(0 if OUT.exists() else 1)
    OUT.parent.mkdir(parents=True, exist_ok=True)
    OUT.write_text(json.dumps(build(raw), separators=(",", ":")))
    print(f"wrote {OUT}")


if __name__ == "__main__":
    main()
