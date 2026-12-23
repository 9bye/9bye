# Hi, I'm Rauan Togyzbai 👋

**Data Engineering & Applied AI** · Almaty, Kazakhstan · [LinkedIn](https://www.linkedin.com/in/rauan-9bye/) · [Email](mailto:rauant03@gmail.com)

I study Data Science at Narxoz University and expect to graduate in 2027. I'm looking for junior roles in data engineering and AI automation.

During my **Data Engineering internship at Bank CenterCredit**, I automated data warehouse exports with Python and reconciled reporting tables against source records. Using Oracle execution plans, partition pruning, and indexed joins, I cut query runtime in testing from **about 60 seconds to 15 seconds**.

I'm currently building a validator for Kazakhstani invoices. It checks identifiers, currency, and totals in Python. My next step is to test how reliably a language model can extract those fields from PDFs in Kazakh and Russian.

## Selected projects

### [AI Requirements Validator](https://github.com/9bye/ai-requirements-validator) · BCC-HUB × MNU FinTech Hackathon

The agent checks software requirements for contradictions and links findings to the source text. In one [sample report](https://github.com/9bye/ai-requirements-validator/blob/main/reports/report.md), it flagged a mismatch between an API's stated purpose and its HTTP method. The endpoint was supposed to save a spending limit but used `GET`.

### [Olist Marketplace Analytics](https://github.com/9bye/Olist-PowerBI-Project) · Team project

How do delivery delays relate to customer ratings? Our team explored that question in [Power BI](https://github.com/9bye/Olist-PowerBI-Project/blob/master/report/Final_Project.pbix) using a star schema, Power Query, and DAX measures for orders, payments, and reviews.

### [Amazon Review Sentiment Analysis](https://github.com/9bye/amazon-reviews-sentiment-analysis) · NLP

I compared three classifiers on 4,034 held-out reviews. A linear SVM missed 138 positive reviews, down from 275 with Naive Bayes, but produced 39 more false positives. [View the notebook](https://github.com/9bye/amazon-reviews-sentiment-analysis/blob/main/amazon-reviews-sentiment-analysis.ipynb)

## Tools I use

- **Data engineering** · Python, Oracle PL/SQL, PostgreSQL, SQLAlchemy, pandas
- **AI & automation** · n8n, OpenAI API, PyTorch, scikit-learn
- **Validation & reporting** · Pydantic, pytest, Power BI, DAX
