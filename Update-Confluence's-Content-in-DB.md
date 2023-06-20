# Update Confluence's Content in DB

The Scraper confluence_preprocessor.py is a script designed to connect with Supabase and Confluence through their respective APIs. Its main purpose is to scrape content from Confluence and store it in a database (DB) for further processing. 

This documentation outlines the functionality and workflow of the script.

## Workflow Overview

### Connection Setup
The Scraper Confluence Preprocessor establishes connections with Supabase and Confluence APIs, enabling communication and data retrieval.

### Initial Run
During the first run of the script, what occurs when the DB is empty. 

The script fetches all data from Confluence and stores it in the DB. This includes the text content, meta_data (consisting of page ID and last update information), and embeddings of the text. 

### Fetching and Processing Data
In subsequent runs, the script fetches the meta_data column from the DB and stores it in a dictionary. Simultaneously, it retrieves the content of each Confluence page and organizes it as a list of objects. Each object contains the page ID, content, and last update information. This step prepares the script to compare and update the DB with any changes.

### Updating the Database
For each Confluence page, the script follows these steps:

1. If the page ID is not present in the dictionary, it indicates a new page that needs to be saved in the DB.
2. If the page ID is already in the dictionary, it means the page has been previously scraped. The script compares the last update of the page with the last update in the dictionary.
   - If the last updates match, it implies that the page is already in the DB, and no update is required. Thus, the page is removed from the list of objects.
   - If the last updates differ, it indicates a new version of the page. The script updates the corresponding entry in the DB with the new content.
3. After processing each page, the script sets the value of the page ID to None in the dictionary to keep track of its status.

### Removing Deleted Pages
Once all pages have been processed, the script iterates through the dictionary and identifies pages with a non-None value. These pages have been deleted from Confluence and should be removed from the DB accordingly. This step ensures that the DB reflects the most up-to-date content available in Confluence.

## Conclusion
The Scraper Confluence Preprocessor script provides a streamlined approach for scraping Confluence content and managing its storage in a database. By checking the last update data, unnecessary updates are avoided, reducing the load on the DB and only saving the changed files.

## Disclaimer
Please note that the last update information retrieved from Confluence only contains the date in the day format. This means that multiple updates made on the same day are not distinguishable, as the last update time remains the same. Consequently, it may not be possible to update such pages in the DB accurately.
