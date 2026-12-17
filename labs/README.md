# Lab guides: Build Real-Time AI on Microsoft Fabric

Seven labs build one connected solution for Brightcart, an invented online shop. Two optional labs go further. Do labs 1 to 7 in order: each one uses what the one before it built.

| Lab | You build | Guide |
|---|---|---|
| 1 | A lakehouse, shortcuts to the reference tables, and a pipeline that lands five history files | [PDF](Lab%201%20-%20Land%20the%20data%20-%20Lab%20guide.pdf) |
| 2 | Clean silver tables, then gold tables with sixteen features and no data leakage | [PDF](Lab%202%20-%20Bronze%20to%20silver%20to%20gold%20features%20-%20Lab%20guide.pdf) |
| 3 | Two models in one experiment, with the better one registered as version 1 | [PDF](Lab%203%20-%20Train%2C%20track%2C%20register%20-%20Lab%20guide.pdf) |
| 4 | A live endpoint, and a checkout app that asks it for the risk of each order | [PDF](Lab%204%20-%20Real-time%20endpoint%20and%20checkout%20app%20-%20Lab%20guide.pdf) |
| 5 | A stream of checkouts, a live dashboard, and an alert for risky orders | [PDF](Lab%205%20-%20Stream%2C%20live%20dashboard%2C%20alert%20-%20Lab%20guide.pdf) |
| 6 | A nightly scoring pipeline and a Power BI report | [PDF](Lab%206%20-%20Batch%20scoring%2C%20orchestration%2C%20Power%20BI%20-%20Lab%20guide.pdf) |
| 7 | Version 2 of the model with no change to the app, then a clean shutdown | [PDF](Lab%207%20-%20Operate%20versions%2C%20lineage%2C%20cost%20-%20Lab%20guide.pdf) |
| Optional 3.8 | Copilot and a Fabric data agent. Needs a paid F2 capacity or higher | [PDF](Optional%203.8%20-%20AI%20layer%20on%20paid%20capacity%20-%20Lab%20guide.pdf) |
| Optional 3.9 | The same model served from Azure Machine Learning. Needs an Azure subscription | [PDF](Optional%203.9%20-%20Azure%20ML%20managed%20online%20endpoint%20-%20Lab%20guide.pdf) |

## Before you start

1. Have a Fabric trial and a browser. Labs 1 to 7 run on the trial. Lab 4 also needs Python 3.11 or later and permission to register an app in Microsoft Entra.
2. Select **Code**, then **Download ZIP**, on the main page of this repository, and unpack it. The paths in the guides, such as `fabric/notebooks/nb_01_bronze_to_silver.ipynb`, start at that main folder, not at `labs`.
3. If you skipped the tour lessons, do Step 0 of Lab 1. It creates the reference tables for you.

## Good to know

- Fabric changes often. If a label differs a little from a guide, look for the closest match.
- Where a guide says "see the ML cards PDF", that document comes with the full course.
- Keep your own `.env` file to yourself. It holds your keys and ids.
- When you finish a session, switch off the endpoint, the schedule and the alert: see `ops/cleanup.md`.

© Gennoor Tech. Use these files for your own learning. Please do not resell or republish them.
