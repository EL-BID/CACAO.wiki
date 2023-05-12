# Memory Requirements vs File Sizes

##

**CACAO** may work with files of different sizes: big (in the order of GB) or small ones (in the order of KB). The memory specification for the 'validator' and 'etl' components are paramount for determining the time consumed and the maximum file size cap. There is no deterministic rule for these parameters, so some testing experiments may be necessary in order to find the ideal specs for a concrete scenario.

Here we present some of our findings, considering different testing environments with different sizes and considering a particular file structure.

# Data structure used for tests 

For the purpose of testing different file sizes, we begin defining a data structure that resembles a real case scenario: 'Sales' operations. This is a simple data structure containing only a few columns identifing taxpayers, consumers, products and prices. This is what it looks like:

![image](https://github.com/EL-BID/CACAO/assets/23564485/dd6ef61b-3758-4ad5-a1d4-5603799def4d)

After defining the data structure of our 'Sales template', we define the 'file input mapping' that we are going to use in our tests. In this case, we have defined a simple XLSX file format which maps columns with some specific names to their corresponding fields.

![image](https://github.com/EL-BID/CACAO/assets/23564485/ef54856e-d3ca-470a-b54a-1dbc27d4b2c2)

We also have configured a similar 'file input mapping' for the same template with the CSV file format. So, in the end, our 'Sales template' has two different options of 'file inputs': XLSX or CSV.

After these configurations, we use the 'System Operations' console in CACAO for generating 'random data', according to these data structures, given a 'random seed' and also the number of lines. For example, the following command line will create 1 document with 100.000 lines according to the 'Sales' document template, with references to the year '2022' and using the text 'SEED1' as 'random seed'.

```
samples -bg -d Sales -ldoc 1 -lrec 100000 -p 2022 -s SEED1 -y 2022
```

This is what this random data looks like with these parameters.

![image](https://github.com/EL-BID/CACAO/assets/23564485/dc3c6db1-da29-4302-b49a-dfc071a49a8f)

Using the same command line with different values for the 'lrec' parameter (which is used for defining the 'number of lines') we have created three different files with different sizes:

100,000 lines 
1,000,000 lines 
10,000,000 lines 

In some of our testes we have used the CSV file format, and in others we have used the XLSX file format.


# Results

We have tested CACAO with the same test files in three different computer environments with different memory specifications for the 'validator' component (i.e.: not only the total memory in each testing machine is different, but also the total memory configured for the 'validator' component within 'docker-compose.yml' is also different). 

These are the results

> Note: the memory informed is the memory reserved for the 'validator' component alone - the actual memory for the entire system is bigger.

2 GB RAM, 4 CPU (AMD @ 2.5 GHz) 

| Rows in File | File Type | File Size | Duration/Outcome in Validator
| -- | -- | -- | --
| 100,000 | XLSX | 10 MB | 3 min
| 100,000 | CSV | 12 MB | 2 min
| 1,000,000 | CSV | 129 MB | Error: Out of Memory
| 10,000,000 | CSV | 1.2 GB | - did not test - 

8 GB RAM, 4 CPU (AMD @ 2.5 GHz) 

| Rows in File | File Type | File Size | Duration/Outcome in Validator
| -- | -- | -- | --
| 100,000 | XLSX | 10 MB | 2 min
| 100,000 | CSV | 12 MB | 2 min
| 1,000,000 | CSV | 129 MB | 5 min
| 10,000,000 | CSV | 1.2 GB | Error: Out of Memory 

24 GB RAM, 6 CPU (Intel Core i7 @ 3.6 GHz) 

| Rows in File | File Type | File Size | Duration/Outcome in Validator
| -- | -- | -- | --
| 100,000 | XLSX | 10 MB | 15 sec
| 100,000 | CSV | 12 MB | 17 sec
| 1,000,000 | CSV | 129 MB | 2 min
| 10,000,000 | CSV | 1.2 GB | 19 min 

