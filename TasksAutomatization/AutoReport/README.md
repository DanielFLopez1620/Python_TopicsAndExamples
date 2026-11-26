# Tasks Automatization | AutoReport

Generates an Excel report from supermarket sales data. Based on [Frank Andrade's Auto Market Report](https://www.youtube.com/watch?v=PqiwVp53ftU&list=PLxYZ6JuFZuoYsbJuR_ukb0w1Yz4HlUq_c&index=10&t=1037s).

| File | Description |
| --- | --- |
| [generate_report.py](generate_report.py) | Reads the sales data and builds the summarized report. |
| [path_helps.py](path_helps.py) | Helper to build OS-independent paths. |
| `supermarket_sales.xlsx` | Input data. |
| `sales_2022.xlsx` | Generated report. |

~~~bash
pip install pandas openpyxl
~~~
