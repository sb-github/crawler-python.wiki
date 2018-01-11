![](https://github.com/sb-github/resources/blob/master/crawler.png)

**Crawler** works in the following way:

1. **Extractor** calls **Crawler** through the **API Model**.
2. **API Model** sends a request to the **Orchestra**.
3. **Orchestra** calls **Crawler** itself.
4. **Cron Job** checks a _raw_vacancy_ document for new vacancies.
5. If there are new records, **Cron** sends a request to **Orchestra** to run **graph_skills script** and to process vacancy.