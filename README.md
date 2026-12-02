# Diet plan dashboard

Static, self-contained HTML output from the private `ons96/diet-cost-optimizer`
planner. Public only so GitHub Pages can serve it on a free account.

Regenerate locally:

    python3 diet/diet_planner.py --requirements diet/config.yaml \
      --profile male-30-gluten-free --budget 60 \
      --dashboard out/diet.html --export-csv out/

Then copy `out/diet.html` to `index.html` here.

No accounts, no tracking, no external assets.
