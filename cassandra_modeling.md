* Partition key columns support the = operator;
* The last column in the partition key supports the IN operator;
* Clustering columns support the =, >, >=, <, and <= operators;
* Secondary index columns support the = operator;
* Modelling one-to-one relationships can be done by using a single PRIMARY / PARTITION KEY.
* Modelling one-to-many relationships can be done by using a COMPOUND KEY.
* Modelling many-to-many relationships can be done by using a COMPOSITE KEY.