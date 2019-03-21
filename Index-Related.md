
* Get a list of available indices  
    >[Answer](https://answers.splunk.com/answers/39370/is-it-possibl-to-get-a-list-of-available-indices.html)  
    >`| eventcount summarize=false index=* | dedup index | fields index`  
    >Or  
    >`| REST /services/data/indexes | table title | dedup title`

* End
