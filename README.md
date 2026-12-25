# Build Real-Time AI on Microsoft Fabric: labs

Lab guides, data, notebooks and the checkout app of the course. You build one connected system for Brightcart, a fictional online shop: the checkout knows, before the customer pays, whether an order is likely to arrive late.

- **Videos:** [playlist on YouTube](https://www.youtube.com/playlist?list=PLUpYGLD3hQ_E)

## Lab guides

Step-by-step guides for the labs, in the folder [`labs`](labs). The data, notebooks, queries and app they use are in the other folders of this repository.

| Lab | You build | Guide |
|---|---|---|
| 1 | A lakehouse, shortcuts to the reference tables, and a pipeline that lands five history files | [PDF](labs/Lab%201%20-%20Land%20the%20data%20-%20Lab%20guide.pdf) |
| 2 | Clean silver tables, then gold tables with sixteen features and no data leakage | [PDF](labs/Lab%202%20-%20Bronze%20to%20silver%20to%20gold%20features%20-%20Lab%20guide.pdf) |
| 3 | Two models in one experiment, with the better one registered as version 1 | [PDF](labs/Lab%203%20-%20Train%2C%20track%2C%20register%20-%20Lab%20guide.pdf) |
| 4 | A live endpoint, and a checkout app that asks it for the risk of each order | [PDF](labs/Lab%204%20-%20Real-time%20endpoint%20and%20checkout%20app%20-%20Lab%20guide.pdf) |
| 5 | A stream of checkouts, a live dashboard, and an alert for risky orders | [PDF](labs/Lab%205%20-%20Stream%2C%20live%20dashboard%2C%20alert%20-%20Lab%20guide.pdf) |
| 6 | A nightly scoring pipeline and a Power BI report | [PDF](labs/Lab%206%20-%20Batch%20scoring%2C%20orchestration%2C%20Power%20BI%20-%20Lab%20guide.pdf) |
| 7 | Version 2 of the model with no change to the app, then a clean shutdown | [PDF](labs/Lab%207%20-%20Operate%20versions%2C%20lineage%2C%20cost%20-%20Lab%20guide.pdf) |
| Optional 3.8 | Copilot and a Fabric data agent. Needs a paid F2 capacity or higher | [PDF](labs/Optional%203.8%20-%20AI%20layer%20on%20paid%20capacity%20-%20Lab%20guide.pdf) |
| Optional 3.9 | The same model served from Azure Machine Learning. Needs an Azure subscription | [PDF](labs/Optional%203.9%20-%20Azure%20ML%20managed%20online%20endpoint%20-%20Lab%20guide.pdf) |

Course page: [gennoor.com/studio/build-real-time-ai-on-microsoft-fabric](https://www.gennoor.com/studio/build-real-time-ai-on-microsoft-fabric)

## Which video goes with which lab

The module video shows every lesson of the lab in order. The topic videos are shorter and cover one subject each. [Full course in one video](https://youtu.be/Hfl4eQZGPak).

| Lab | Module video | Topic videos |
|---|---|---|
| 1 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Fabric Data Factory: Dataflow Gen2, Pipeline and Copy Job](https://youtu.be/OOLZ8ORziJ0) |
| 2 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Microsoft Fabric Notebooks: Bronze, Silver, Gold with Spark](https://youtu.be/_PwMBq2U4U8) |
| 3 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Train an ML Model in Microsoft Fabric: MLflow and LightGBM](https://youtu.be/Mgly8147aTg) |
| 4 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Deploy an ML Model: Fabric Endpoint vs Azure ML Endpoint](https://youtu.be/SQy3FohcTuQ) |
| 5 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Fabric Real-Time Intelligence: Live Dashboard and Alerts](https://youtu.be/EHYeScXjTtY) |
| 6 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Power BI on Microsoft Fabric: Build a Direct Lake Report](https://youtu.be/zJbCvM9z71k) |
| 7 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Deploy an ML Model: Fabric Endpoint vs Azure ML Endpoint](https://youtu.be/SQy3FohcTuQ) |
| Optional 3.8 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Microsoft Fabric Copilot and Data Agents: Ask Your Data](https://youtu.be/Xeulbc7Pksc) |
| Optional 3.9 | [Module 3](https://youtu.be/SlHhDP1nKW4) | [Deploy an ML Model: Fabric Endpoint vs Azure ML Endpoint](https://youtu.be/SQy3FohcTuQ) |

## What is in the folders

| Folder | What |
|---|---|
| `labs/` | the step-by-step guides |
| `data/` | made-up shop data (customers, orders, shipments, weather), and the script that creates it |
| `fabric/` | notebooks, SQL, KQL, report and pipeline notes for each lab |
| `app/checkout-simulator` | the checkout app. It runs without Fabric in practice mode |
| `contracts/` | the shape of the data the app and the model exchange |
| `ops/` | cost rules and the clean-up list |

## Start

1. Get a Microsoft Fabric trial. Labs 1 to 7 run on it. Only the optional labs 3.8 and 3.9 need a paid capacity or an Azure subscription.
2. Follow the labs in order. Every lab ends with a checkpoint and a short "If this fails" box.
3. The app: `cd app/checkout-simulator`, `pip install -r requirements.txt`, `streamlit run app.py`. Live mode needs the `.env` file you make in Lab 4. Keep that file on your computer.
4. Turn off endpoints and schedules after each session. `ops/cleanup.md` has the list.

All data is made up.
