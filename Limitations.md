# Limitations  

This page describes some known limitations and considerations for the technologies used in this project, namely Delta Lake and the Scrapy web‑scraping framework. Understanding these limitations will help you plan workarounds and choose the right tool for each task.  

## Delta Lake  

Delta Lake provides ACID‑compliant tables on top of parquet files, but there are some operational caveats and platform‑specific gaps:  

- **Single workspace writes on S3:** When storing Delta tables on Amazon S3, multi‑cluster writes are only supported within a single Databricks workspace. Writing to the same S3‑backed table from multiple workspaces can corrupt or lose data.  
- **Large numbers of files:** Tables with many small files can suffer poor performance. Databricks recommends compacting data files so the total number of files (per table or per partition) remains under about 1 000.  
- **Write concurrency:** Each update to a Delta table acquires a version lock. High numbers of concurrent writers can cause contention; coalescing multiple actions into fewer commits reduces this overhead.  
- **Platform compatibility:**  
  - *Amazon EMR:* Delta Lake is only supported on EMR 6.9.0 or later. Certain features (Delta Universal Format/UniForm and conversion to Iceberg) aren’t supported, and early EMR versions had issues renaming columns that could null out data.  
  - *Microsoft Fabric:* Lacks support for V2 checkpoints, identity column writes, Delta Live Tables and some Delta Lake 3.x/4.x features.  
  - *HeatWave Lakehouse:* MySQL HeatWave Lakehouse can read Delta tables but cannot create, update or write them.  
- **MERGE overhead:** MERGE operations rewrite entire Parquet files and create a new version for each update. This provides time‑travel support but can be expensive for frequent small updates.  

## Scrapy  

Scrapy is a powerful Python framework for crawling and scraping static HTML pages at scale. However, it has a few notable limitations:  

- **No JavaScript rendering:** Scrapy doesn’t execute client‑side JavaScript or handle AJAX requests. Sites that rely on dynamic content will require tools like Selenium, Playwright or third‑party services to render pages.  
- **Potential IP bans:** Aggressive crawling can trigger anti‑bot measures. Scrapy’s built‑in throttling helps regulate request rates, but you may still need rotating proxies or user‑agent rotation to avoid bans.  
- **Extensions for advanced features:** Scrapy focuses on performance and core features; advanced tasks such as JavaScript rendering, CAPTCHA solving or sophisticated anti‑bot evasion require community or custom extensions.  

Use these considerations to plan your architecture and decide when to leverage alternative tools or additional layers (e.g. Spark concurrency tuning, file compaction, Selenium integration or proxy services). 