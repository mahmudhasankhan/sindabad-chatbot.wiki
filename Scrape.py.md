## Overview

This Python script is designed to scrape product data from an e-commerce website. It does so by first extracting links to product categories, then gathering product links from each category, and finally scraping product details from individual product pages. The script performs web scraping using Selenium and BeautifulSoup and saves the collected product data in a CSV file. Logging is used to track the progress and issues during the scraping process.

### Key Libraries and Modules Used

- time: Used for pausing the program to wait for the pages to load.
- argparse: Used to parse command-line arguments (specifically the URL of the webpage to scrape).
- pandas: Used to store and manipulate the scraped data in the form of a DataFrame and save it as a CSV file.
- os: Used to handle file path operations (check if a CSV file exists or not).
- logging: Used for logging messages to keep track of script execution, including information, warnings, and errors.
- BeautifulSoup (from bs4): Used for parsing HTML content and extracting data.
- selenium.webdriver: Provides a mechanism for web scraping by controlling a web browser (in this case, Chrome).
- tqdm: Used to display progress bars during loops to indicate the current progress of the scraping process.

### Constants

```python
PATH = "./data/product_list.csv"

```
PATH: The file path where the final product data will be saved as a CSV file.

```python
SUB_CATEGORY_CLASS_ATTR = "list-card-image"
CATEGORY_CLASS_ATTR = "text-dark"
PRODUCT_CLASS_ATTR = 'row product-row-scroll'
PRODUCT_LINK_CLASS_ATTR = "details-link"
PRODUCT_DIV_CLASS_ATTR = "osahan-main-body py-3 py-md-4"
```
- SUB_CATEGORY_CLASS_ATTR: The class attribute used to identify the sub-category images in the HTML.
- CATEGORY_CLASS_ATTR: The class attribute used to identify the anchor tags for sub-category links.
- PRODUCT_CLASS_ATTR: The class attribute used to identify the rows containing product information.
- PRODUCT_LINK_CLASS_ATTR: The class attribute used to identify the product detail page links.
- PRODUCT_DIV_CLASS_ATTR: The class attribute used to identify the div containing product descriptions on the product page.

### Functions

```python
def initialize_browser():
    driver = webdriver.Chrome()
    logging.info("Web driver initialized")
    return driver
```
- Purpose: Initializes a Chrome WebDriver to control the browser for web scraping.
- Returns: A webdriver.Chrome() instance, which will be used for web scraping.

```python
def sub_category_link_scraper(args, driver):
    logging.info("Started scraping sub-category links")
    URL = args.url

    if URL is None:
        logging.critical("Exception has occurred, URL is None!")
        raise Exception("Webpage URL must not be None!")
    else:
        driver = webdriver.Chrome()
        driver.get(URL)

    time.sleep(15)
    soup = BeautifulSoup(driver.page_source, "html.parser")

    special_divs = soup.find_all('div', {'class': SUB_CATEGORY_CLASS_ATTR})
    links_of_sub_categories = []

    for div in tqdm(special_divs, desc="scraping sub-category links"):
        for item in div.find_all('a', attrs={"class": CATEGORY_CLASS_ATTR}):
            links_of_sub_categories.append(item['href'])
    print(links_of_sub_categories, end='\n')
    driver.quit()
    logging.info("web driver stopped")
    return links_of_sub_categories
```
- Purpose: Scrapes the sub-category links from the provided URL.
- Steps:
  1. It retrieves the webpage using Selenium.
  1. It waits for 15 seconds to ensure the page is fully loaded.
  1. It parses the page content with BeautifulSoup.
  1. It identifies the div elements containing sub-category links based on a class attribute and extracts the links.
Arguments:
- args (from argparse): Contains the URL to scrape.
- driver: The Selenium WebDriver instance.
- Returns: A list of URLs for the sub-categories.

```python
def product_link_scraper(driver, sub_category_links):
    logging.info("Started scraping products from sub-category links")
    links_of_products = []

    for i, url in enumerate(tqdm(sub_category_links, desc=f"scraping products for each sub category urls")):
        url = "https://sindabad.com" + url
        driver.get(url)
        time.sleep(15)
        soup = BeautifulSoup(driver.page_source, "html.parser")
        special_divs = soup.find_all('div', {'class': PRODUCT_CLASS_ATTR})

        for div in tqdm(special_divs, desc="scraping product links"):
            for item in div.find_all('a', attrs={"class": PRODUCT_LINK_CLASS_ATTR}):
                links_of_products.append(item['href'])

    driver.quit()
    logging.info("web driver stopped")
    logging.info("Scraping products from sub-category links is complete")
    print(links_of_products, end='\n')
    return links_of_products
```
- Purpose: Scrapes product links from each sub-category.
- Steps:
  1. Iterates through the list of sub-category links.
  1. Opens each sub-category URL and waits for the page to load.
  1. Extracts product links from each page.
  1. Collects these product links into a list.
- Arguments:
   1. driver: The Selenium WebDriver instance.
   1. sub_category_links: A list of sub-category URLs.
- Returns: A list of product URLs.

```python
def product_scraper(driver, product_links):
    logging.info("Product scraper has started")

    data = {
        "product link": [],
        "product details": [],
    }

    for i, link in enumerate(tqdm(product_links, desc="scraping product details")):
        product_link = "https://sindabad.com" + link
        driver.get(product_link)
        time.sleep(15)
        soup = BeautifulSoup(driver.page_source, "html.parser")
        product_desc = soup.find("div", {"class": PRODUCT_DIV_CLASS_ATTR})

        data["product link"].append(product_link)
        texts = ""
        for li in product_desc.find_all("li"):
            if li.text != "":
                texts += li.text + ", "

        data["product details"].append(texts)

    driver.quit()
    logging.info("Web driver stopped")
    logging.info("Finished scraping products")
    return data

```
- Purpose: Scrapes detailed information for each product from its individual page.
- Steps:
  1. Iterates through the list of product URLs.
  1. Opens each product page and waits for it to load.
  1. Extracts product details (e.g., features) by parsing the li elements on the page.
  1. Collects the product link and details into a dictionary.
- Arguments:
  1. driver: The Selenium WebDriver instance.
  1. product_links: A list of product URLs.
- Returns: A dictionary with two keys: product link and product details.

```python
def main():
    logging.basicConfig(level=logging.INFO,
                        format="%(asctime)s %(levelname)s %(message)s",
                        datefmt="%Y-%m-%d %H:%M:%S",
                        filename="./logs/scrape_data.log")
    parser = argparse.ArgumentParser()
    parser.add_argument("--url",
                        type=str,
                        default=None,
                        help="URL of the webpage that you want to scrape data from")
    args = parser.parse_args()
    logging.info("Web scraping started")
    start_time = time.time()

    driver = initialize_browser()
    sub_category_links = sub_category_link_scraper(args, driver)

    driver = initialize_browser()
    links = product_link_scraper(driver, sub_category_links)

    driver = initialize_browser()
    data = product_scraper(driver, links)

    dataframe = pd.DataFrame.from_dict(data)

    logging.info("Saving the data into a csv file")
    if os.path.exists(PATH):
        print(f"csv file exists at {PATH}")
        dataframe.to_csv(PATH, mode="a", header=False, index=False)
    else:
        print(f"file doesn't exist, creating at {PATH}")
        dataframe.to_csv(PATH, header=True, index=False)

    logging.info(f"Finished saving the data in a csv file at {PATH}")
    elapsed = (time.time() - start_time) / 60
    print(f'Total elapsed time: {elapsed:.2f} min')
    logging.info(f'Total elapsed time: {elapsed:.2f} min')

```
- Purpose: This function serves as the main entry point of the script.
- Steps:
  1. It configures the logging and parses command-line arguments (URL).
  1. Initializes the WebDriver and starts scraping sub-category links.
  1. It then scrapes product links for each sub-category.
  1. Finally, it scrapes detailed product information.
  1. The data is saved to a CSV file, either by appending to an existing file or creating a new one if it doesn't exist.
  1. The total execution time is logged and printed.

