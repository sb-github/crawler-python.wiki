![](https://github.com/sb-github/crawler-python/blob/develop/src/wiki/images/crawler.png)

**Crawler** works in the following way:

1. **Extractor** runs **Crawler** through the **API** using Crawler's ID.  
   a. **API** sends a request to the **Orchestra**.  
   b. **Orchestra** calls **Crawler** itself.
2. **Crawler** is checking job sites and looking for vacancies, in which _search_word_ is found and writes them down in a raw_vacancy document.  
3. **Cron Job** checks a _raw_vacancy_ document and _parsed_vacancy_ for new vacancies (status: "new").  
   a. If there are new records in _raw_vacancy_ document, **Cron** sends a request to **Orchestra** to run **Parser** and to process vacancy.  
   b. If there are new records in _parsed_vacancy_ document, **Cron** sends a request to **Orchestra** to run **graph_macker** and to process skills.