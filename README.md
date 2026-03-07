# HTML Quick Styler

## Project Description

HTML Quick Styler is a web-based tool that automatically formats and beautifies HTML code.
The project helps developers clean messy HTML code and apply consistent indentation and structure for better readability.

This project is developed using **Python and Streamlit** and can be run easily in **Google Colab or local environments**.

---

## Features

* Automatically formats HTML code
* Improves indentation and readability
* Simple and user-friendly interface
* Instant preview of formatted HTML
* Works directly in the browser using Streamlit

---

## Technologies Used

* Python
* Streamlit
* BeautifulSoup4
* HTML Parser (lxml)

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/html-quick-styler.git
cd html-quick-styler
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Project

### In Local System

```bash
streamlit run app.py
```

### In Google Colab

```python
!pip install streamlit pyngrok beautifulsoup4 lxml
!streamlit run app.py & npx localtunnel --port 8501
```

---

## Project Structure

```
html-quick-styler
│
├── app.py
├── requirements.txt
├── README.md
└── assets/
```

---

## Example Use Case

Paste unformatted HTML code into the input box and the tool will automatically format it into clean and readable HTML.

---

## Future Improvements

* CSS formatting support
* JavaScript formatting
* Download formatted HTML file
* Dark mode UI

---


