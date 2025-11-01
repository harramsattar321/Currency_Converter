# 💱 Currency Converter

A simple Currency Converter Web App built using HTML, CSS, and JavaScript.  
It allows users to convert currency values between different countries using real-time exchange rates and also displays country flags automatically.

---

## 🚀 Features
- Convert between any two currencies in the world  
- Auto-update country flags when you change the currency  
- Live exchange rates fetched from an online API  
- Default setup: From USD 🇺🇸 to PKR 🇵🇰  
- Easy to use and responsive design  

---

## 🧠 How It Works

### 1. HTML Structure
The HTML file creates the main layout of the web page.  
It includes:
- A box to enter the amount  
- Two dropdown menus to choose “From” and “To” currencies  
- Flag images that change when you select a new currency  
- A button to get the exchange rate  
- A message area to show the converted amount  

---

### 2. JavaScript Logic

The JavaScript code is divided into three main parts.

#### (1) Dropdown Setup
This part fills both dropdown menus with all available currencies.  
It also sets the default currencies:
- From → USD  
- To → PKR  

When you change a currency in the dropdown, the related flag image updates automatically.

---

#### (2) Flag Update Function
This function changes the country flag beside the dropdown.  
When a new currency is selected, it finds the related country code and updates the flag image accordingly.  
For example, if you choose INR, the Indian flag 🇮🇳 appears.

---

#### (3) Conversion Function
This part runs when you click the “Get Exchange Rate” button.  
It takes the amount entered by the user and fetches the latest exchange rate from an online API.  
Then, it calculates the converted amount and shows the result on the screen.  

If something goes wrong, like no internet or API error, it shows a message saying  
“Error fetching exchange rate. Please try again.”

---

## 🔗 API Used
This project uses the ExchangeRate API (via a free CDN link) to get live exchange rate data for all currencies.

---

## 🧩 Files Included
| File Name | Description |
|------------|-------------|
| index.html | Main structure of the Currency Converter |
| style.css | Styling for the layout and design |
| app.js | Handles fetching of exchange rates and showing results |

---

## 🖥️ Example Output
Example conversion result:  
**1 USD = 278.45 PKR**  

When currencies are changed:  
**1 INR = 0.012 USD**

---

## ❤️ Made With
- HTML5  
- CSS3  
- JavaScript  
- FlagsAPI for country flags  
- ExchangeRate API for live data  

---

 
BS Computer Science – Namal University  
Passionate about Web Development and Real-World Projects
