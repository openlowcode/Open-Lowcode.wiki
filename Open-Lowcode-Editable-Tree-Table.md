# The story

The Editable Tree table widget has been introduced with [Open Lowcode Release 1.7](https://github.com/openlowcode/Open-Lowcode/releases/tag/v1.7.0). It is the most powerful widget to date on the path to provide spreadsheet-like ergonomics. Spreadsheets are the preferred tool in enterprises, and rightly so. They provide a quick way to read, analyze and modify data sets of hundreds or thousands of rows, which represent 90% of the daily office work.

This component incorporates the following great features of spreadsheets:
* easy edition in a table. You can modify dozens or hundreds of data rows in one action without parasite clicks and actions (search objects, open first object...)
* provide totals for amounts entered while edition is made (without any roundtrip to a server)

It also improves on what the spreadsheet can offer:
* each cell is a data object with its full history and business rules
* data can be organized by more than 2 dimensions. One Dimension is used for columns, and several dimensions can be put in the hierarchical tree for rows.

![Editable Tree Table concept](htt``````ps://openlowcode.com/wp-content/uploads/2020/05/editabletreetableconcept.png)

As any feature in Open Lowcode, it is completely agnostic to the business process it is used in. You may want to use it to enter grades for a school, financial data or anything else.

# The component

The editable tree table component is available as a [standalone component](https://github.com/openlowcode/Open-Lowcode/blob/master/src/org/openlowcode/client/graphic/widget/table/EditableTreeTable.java).

The component takes as input an array of objects, each object representing a cell. It orders and displays them by assigning attributes of objects to lines or columns and displaying the payload in the corresponding cell.

Here is an actual example

```
EditableTreeTable<TestObject1> mockupgrid = new EditableTreeTable<TestObject1>(objects);
mockupgrid.setLineGrouping((a) -> (a.getChoice1()), (a) -> (a.getKey()), (a) -> (a.getLabel()));
mockupgrid.setLineGrouping((a) -> (a.getChoice2()), (a) -> (a.getKey()), (a) -> (a.getLabel()));
mockupgrid.setColumnReadOnlyField("Status",(a)->(a.getStatus()), (a)->(a.getKey()),(a)->
		(a.getLabel()),EditableTreeTable.GROUPING_SAME);
mockupgrid.setColumnGrouping((a) -> (a.getTimeperiod()), 
	(a) -> (a.encode()), 
	(a) -> (a.toString()),(a)-> (a.getBigdecimal()),
	(a,b)-> a.setBigdecimal(b),"EAC",
        EditableTreeTable.GROUPING_SUM,EditableTreeTable.BIGDECIMAL_OPERATOR,
	new BigDecimalFormatValidator(7,2));
```

![Actual Component](https://openlowcode.com/wp-content/uploads/2020/05/editabletreetable.png)