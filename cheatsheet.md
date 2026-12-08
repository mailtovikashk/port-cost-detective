#when filtering rows for example

take a variable name and equate it to the logic
example
first read the csv by
df=pd.read_csv("port_calls.csv")

and then variable

jebel_ali = df[df["port"] == "Jebel Ali"]
print(jebel_ali)#

more----****
   filter rows:  df[df["port"] == "Jebel Ali"]
   sum a column: df["cost"].sum()
   group:        df.groupby("month")["cost"].sum()



   ***
   split by ___, look at ___, then do ___

   You wrote	Reads as
df["cost"]	from the table, pick the column named cost
.sum()	run the add-up action
.round(2)	run the rounding action
df[ ...filter... ]	from the table, pick the rows that pass the test

pivot (like Excel): df.pivot_table(index="rows", columns="cols", values="cost", aggfunc="sum")
"#" at line start = Python ignores it (a note, not code)
Terminal = commands (cd, ls, git, python file.py). File = Python code.
Ctrl+C = cancel anything stuck in terminal
- Keyword arguments: inside ( ), each name=value is a setting -> index="vessel", aggfunc="mean"
- Average pivot: df.pivot_table(index="vessel", columns="month", values="cost", aggfunc="mean")
- fill_value=0 is fine for sums, misleading for averages (leave NaN)
- No space after a dot: .sum().sort_values()  not  .sum(). sort_values()