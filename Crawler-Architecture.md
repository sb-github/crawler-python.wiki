//model

**Crawler** works in the following way:

1. **Extractor** runs **Crawler** through the **API**.  
   a. **API** sends a request to the **Orchestra**.  
   b. **Orchestra** calls **Crawler** itself.
3. **Cron Job** checks a _raw_vacancy_ document and _parsed_vacancy_ for new vacancies.
4. If there are new records in _raw_vacancy_ document, **Cron** sends a request to **Orchestra** to run **Parser** and to process vacancy.
5. If there are new records in _parsed_vacancy_ document, **Cron** sends a request to **Orchestra** to run **graph_macker** and to process vacancy.