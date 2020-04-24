## Set synonyms file

```shell
PUT http://localhost:9200/emojis-world
```

### Body

```shell
{
    "settings": {
        "index" : {
            "analysis" : {
                "filter" : {
                    "synonym_filter" : {
                        "type" : "synonym",
                        "synonyms_path" : "analysis/synonyms.txt"
                    }
                },
                "analyzer" : {
                    "synonym_analyzer" : {
                        "tokenizer" : "whitespace",
                        "filter" : ["lowercase", "synonym_filter"] 
                    }
                }
            }
        }
    },
    "mappings": {
        "emojis": {
            "properties": {
              "name": { 
                "type": "text",
                "analyzer": "synonym_analyzer"
              }
            }
        }
    }
}
```

### File emplacement 

#### Local

```shell
/usr/local/etc/elasticsearch/analysis/synonyms.txt
```

#### Production

```shell
/etc/elasticsearch/analysis/synonyms.txt
```

## Update synonyms file

Copy new synonyms.txt file to `elasticsearch/analysis/synonyms.txt`

<a href="#close--open-index">**_Close and open index for this request !!! _**</a>

```shell
PUT http://localhost:9200/emojis-world/_settings
```
### Body

```shell
{
    "index" : {
        "analysis.filter.synonym_filter.synonyms_path" : "analysis/synonyms.txt"
    }
}
```

## Search

```shell
POST http://localhost:9200/emojis-world/emojis/_search
```

### Body

```shell
{
	"query": {
		"match": {
			"name" : "happy"
		}
	}
}
```

## Insert

```shell
POST http://localhost:9200/emojis-world/emojis/_bulk
```

### Body

```shell
{"index":{}}
{"emoji": "😀", "name": "grinning face"}
{"index":{}}
{"emoji": "😼", "name": "cat face with wry smile"}
{"index":{}}
{"emoji": "😊", "name": "smiling face with smiling eyes"}

```
**_Dont forget blanck line at end_**


## Close & open index

```shell
POST http://localhost:9200/emojis-world/_open
```

```shell
POST http://localhost:9200/emojis-world/_close
```

## Remove index

```shell
DELETE http://localhost:9200/emojis-world/
```










