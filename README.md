# Afonso Cordeiro

I have an MSc in Artificial Intelligence and Data Science from the University of Coimbra (final grade 17/20). I'm looking for data scientist, data analyst and data engineer roles.

On the engineering side, I've built a Kafka and Spark pipeline that computes trading signals for 55 US stocks every minute, and a Pentaho ETL that loads 90,000 job market records from 9 datasets into a PostgreSQL star schema behind Tableau dashboards. For analysis, I built a Dash dashboard over more than 3 million LAPD crime records. I also worked with the Figueira da Foz water utility on a time series model, built on flow and pressure data, that detects leaks up to 3 months before past ruptures; it was piloted on one zone of the network.

My thesis is a pair trading system for S&P 500 stocks. An LSTM forecasts the spread between two stocks and a reinforcement learning agent decides when to enter, add capital, cut back or exit. Trained walk forward on 2007 to 2025, it made money in all 16 test scenarios after 0.1% transaction costs, while the fixed rule strategy lost money in every one.

## Languages and tools

![](https://skillicons.dev/icons?i=py,pytorch,sklearn,postgres,kafka,docker,aws,grafana,supabase,mongodb,kubernetes,gitlab,raspberrypi&perline=9&theme=light)

## Featured repos

- [LSTM-RL-Hybrid-Trading-System](https://github.com/AfonsoCord/LSTM-RL-Hybrid-Trading-System): my master's thesis (18/20). An LSTM and a reinforcement learning agent that decide when to add capital to a pair trade. The README opens with a one minute video.
- [realtime-stock-market-pipeline](https://github.com/AfonsoCord/realtime-stock-market-pipeline): live prices for 55 US stocks go through Kafka into Spark Streaming, which computes moving averages, RSI and buy and sell signals every minute. InfluxDB and Grafana show the results and send email alerts.
- [job-market-data-lake-pipeline](https://github.com/AfonsoCord/job-market-data-lake-pipeline): a Pentaho ETL that merges 9 datasets on the global AI job market into a star schema on Supabase, with a random forest forecast of job openings and Tableau dashboards.
- [lapd-crime-dashboard](https://github.com/AfonsoCord/lapd-crime-dashboard): a Plotly Dash dashboard over more than 3 million LAPD crime incidents from 2010 to 2024. GeoPandas maps each incident to a council district, and a user interview guided the final fixes.
- [AWS-System-Design](https://github.com/AfonsoCord/AWS-System-Design): a banking loan platform on AWS. A Step Functions workflow runs Lambda functions that compute a credit score, the data lives in MySQL behind a Django REST API, and customers log in with AWS Rekognition.
- [bayesian-insurance-decision-model](https://github.com/AfonsoCord/bayesian-insurance-decision-model): predicts whether a person buys health insurance from 9 variables on 600 people, fusing Bayesian probabilities. Dropping the insurer's suggestion and physical status raised accuracy from 0.820 to 0.838.
- [simulated-sensor-data-pipeline](https://github.com/AfonsoCord/simulated-sensor-data-pipeline): four producers simulate temperature, humidity and air quality readings and publish them to Kafka. Telegraf writes them into InfluxDB and a Grafana dashboard shows them live through Flux queries, all in Docker Compose.

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/afonso-cordeiro29/)
