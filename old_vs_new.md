---
title: UniProtKB APIs
categories: Text_search,Technical,Website,help
---
This document provides new equivalent APIs for UniProtKB.

|Operation                        |Old API                                                                                    |New API                                                                                                                             |Details    |
|---------------------------------|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-----------|
|Get individual entry             |https://www.uniprot.org/uniprot/P12345                                                     |https://rest.uniprot.org/beta/uniprotkb/P12345                                                                   |a. [Return Fields Migration](return_fields) <br /> b. [_Swagger UI_](https://rest.uniprot.org/beta/docs/#/uniprotkb/getByAccession)|
|Get entries via Lucene query     |https://www.uniprot.org/uniprot/?query=reviewed:yes organism:"Homo sapiens (Human) [9606]" |https://rest.uniprot.org/beta/uniprotkb/search?query=(reviewed:true) AND (organism_id:9606)                                |a. [Return Fields Migration](return_fields) <br /> b. [Query Fields Migration](query-fields) <br /> c. [_Swagger UI_](https://rest.uniprot.org/beta/docs/#/uniprotkb/searchCursor)|
|Download entries via Lucene query|https://www.uniprot.org/uniprot/?query=reviewed:yes+AND+organism:9606&force=true&format=tab|curl -X GET "https://rest.uniprot.org/beta/uniprotkb/stream?query=reviewed:true AND organism_id:9606" -H "accept: text/tsv"|a. [Return Fields Migration](return_fields) <br /> b. [Query Fields Migration](query-fields) <br /> c. [_Swagger UI_](https://rest.uniprot.org/beta/docs/#/uniprotkb/stream)|
