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
                        "synonyms_path" : "analysis/synonym.txt"
                    }
                },
                "analyzer" : {
                    "synonym_analyzer" : {
                        "tokenizer" : "standard",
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

```shell
/usr/local/etc/elasticsearch/analysis
```

## Update synonyms file

```shell
PUT http://localhost:9200/emojis-world/_settings
```

### Body

```shell
{
    "index" : {
        "analysis.filter.synonym_filter.synonyms_path" : "analysis/synonym.txt"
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

## Close & open index

```shell
POST http://localhost:9200/emojis-world/_open
```










