## *5 Best in City Data Scraper*  
The *5 Best in City Data Scraper* is a Python-based web scraping tool designed to extract business details from the 5BestinCity website. This project simplifies the process of gathering data such as city names, business categories, ratings, reviews, and more, saving it into a CSV file for easy analysis.

---

### *Features*  
- *Web Scraping with BeautifulSoup*: Extract data across various cities and business categories.  
- *Dynamic Data Extraction*: Retrieve nested data such as ratings and reviews effortlessly.  
- *CSV Export*: Save all scraped data into a structured CSV file for further use.  

---

### *How It Works*  
1. The script fetches business data from the 5BestinCity website using requests.  
2. HTML content is parsed with BeautifulSoup to extract key details.  
3. Extracted data is structured and saved in a CSV file (5BestinCity.csv).  

---

### *Tech Stack*  
- *Programming Language*: Python  
- *Libraries*:  
  - requests: For HTTP requests to fetch webpage data  
  - BeautifulSoup: To parse and extract HTML content  
  - pandas: For structuring and exporting data into CSV  
- *Data Storage*: CSV File  

---

### *Installation*  
1. Clone this repository:  
   bash  
   git clone https://github.com/JanakDobariya/5bestincity-Scraping 
   cd 5bestincity-Scraping  
     
2. Install the required dependencies:  
   bash  
   pip install -r requirements.txt  
     
3. Run the script:  
   bash  
   python 5bestcity.py  
     
4. The scraped data will be saved as 5BestinCity.csv in the project directory.  



![image](https://github.com/user-attachments/assets/30607075-6f86-46f7-9b5b-896b5b755764)



---

### *Output Format*  
The resulting CSV file contains the following columns:  
- *City*: Name of the city  
- *Business Category*: Category of the business  
- *Business*: Name of the business  
- *Name*: Owner/manager's name  
- *Rate*: Rating of the business  
- *Review*: Number of reviews  

---

### *Limitations*  
- *HTML Structure Dependency: The scraper relies on the current HTML structure of the *5BestinCity website. Any changes to the structure might break the script.  
- *Network Issues*: The scraping process can be affected by connectivity issues or site restrictions.  

---

### *Contributing*  
Contributions are welcome! If you have ideas for new features or improvements, feel free to create an issue or submit a pull request.  

---

### *Author*  
Developed by *Janak Dobariya*. For any questions or suggestions, reach out via GitHub or email.