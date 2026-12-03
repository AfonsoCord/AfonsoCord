# Afonso Cordeiro

I have an MSc in Artificial Intelligence and Data Science from the University of Coimbra (final grade 17/20). I work on machine learning, quantitative finance and data engineering.

For my thesis I built a pair trading system for S&P 500 stocks. An LSTM reads the spread between two stocks and forecasts where it goes next, and a MaskablePPO agent uses that forecast to decide when to enter, add capital, cut back or exit. I trained it walk forward on data from 2007 to 2025. With 0.1% transaction costs it made money in all 16 test scenarios, while the fixed rule strategy lost money in every one.

I have also built a Kafka and Spark pipeline that computes trading signals for 55 US stocks every minute, a Pentaho ETL that loads 90,000 job market records into a PostgreSQL warehouse, VAE, GAN and diffusion models written from scratch in PyTorch, and a loan platform on AWS with face recognition login and a Step Functions credit workflow. I hold the [Claude with Amazon Bedrock](https://verify.skilljar.com/c/6kmwabgvkwzo) certification.

## Languages and tools

![](https://skillicons.dev/icons?i=py,pytorch,sklearn,postgres,kafka,docker,aws,grafana,supabase,mongodb,kubernetes,gitlab,raspberrypi&perline=9&theme=light)

## Featured repos

- [LSTM-RL-Hybrid-Trading-System](https://github.com/AfonsoCord/LSTM-RL-Hybrid-Trading-System): my master's thesis (18/20). An LSTM and a reinforcement learning agent that decide when to add capital to a pair trade. The README opens with a one minute video.
- [realtime-stock-market-pipeline](https://github.com/AfonsoCord/realtime-stock-market-pipeline): live prices for 55 US stocks go through Kafka into Spark Streaming, which computes moving averages, RSI and buy and sell signals every minute. InfluxDB and Grafana show the results and send email alerts.
- [job-market-data-lake-pipeline](https://github.com/AfonsoCord/job-market-data-lake-pipeline): a Pentaho ETL that merges 9 datasets on the global AI job market into a star schema on Supabase, with a random forest forecast of job openings and Tableau dashboards.
- [artbench-generative-models](https://github.com/AfonsoCord/artbench-generative-models): a VAE, a GAN, a DDPM and a DDPM combined with a VAE, trained on 50,000 ArtBench-10 paintings and tuned with Optuna. The best diffusion model reached an FID of 45.7.
- [image-to-prompt-inversion](https://github.com/AfonsoCord/image-to-prompt-inversion): finding the text prompt behind a target image for a latent consistency model with PEZ, scored with CLIP, LPIPS and pixel MSE.
- [AWS-System-Design](https://github.com/AfonsoCord/AWS-System-Design): a banking loan platform in React and Django REST. Customers log in with AWS Rekognition, and a Step Functions workflow runs Lambda functions that score credit before a bank employee decides.
- [blood-cell-image-generation](https://github.com/AfonsoCord/blood-cell-image-generation): a VAE, a GAN and a DDPM generating blood cell images in 8 classes, compared by FID over 5 runs.

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/afonso-cordeiro29/)
