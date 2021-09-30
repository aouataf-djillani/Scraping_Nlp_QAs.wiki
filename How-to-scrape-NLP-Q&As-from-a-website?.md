Welcome to the Scraping_Nlp_QAs wiki!
# A Python code to web-scrape NLP interview questions and answers


Scraping data from websites has never been easier. Today, we are going to extract NLP interview Q&As from a website. This kind of scraped data could be used as a cheat sheet for future job interviews or as a dataset to train a chatbot that speaks NLP !
## Libraries used for Web scraping
As we all know, python offers a variety of libraries that help access websites’ content, extract their data and save it to the format of your choice.  In this article, we will be using the following libraries : 
* **Requests ** :  requests is a library used to request access to the website’s content.
* **Beautifulsoup** :  bs4 is a package for parsing HTML and XML documents and extracting their data
* **Pandas **: Pandas is used to structure the extracted data and store it to many formats.
## Finding the right data sources
While choosing the website that contains useful data for any type of project, the first question we need to ask ourselves should be : 
**Is it legal to scrape data from this website ? **
Here, we are going to scrape  « Machine Learning Interviews website » to extract the questions, and answers in NLP interviews. The URL for this page is : https://machinelearninginterview.com/natural-language-processing-interview-questions/  
It is very important to check Whether this website allows data scraping or not. This type of information is found in the website’s “robots.txt” file. All we  need to do is append “/robots.txt” to the URL of the website we want to scrape. 
After that, we can inspect the web page to see, under which html tag the data we want to scrape is nested by right clicking on the element and then clicking on “Inspect”. In our case, the questions are nested in the <a> tag and the answers are inside the <div> tag. Both <div> and <a> are nested in <li>. 


Running our code will create a CSV file named « nlpqa.csv » that contains our scraped data 





