# algunas notas

## instalar corenlp
seguir los pasos en [web de CoreNLP - Stanford](https://stanfordnlp.github.io/CoreNLP/download.html#steps-to-setup-from-the-official-release): bajar con `wget`, descomprimir con `unzip`, ejecutar com `java 8` (OpenJDK 8 va como piña, buscar como instalarlo en Ubuntu).

## levantar corenlpserver con spanish activado
`sudo java -mx1g -cp "stanford-corenlp-4.2.0/*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -serverProperties StanfordCoreNLP-spanish.properties  -port 9000 -timeout 15000`


## llamar a la api con part of speech + named entity recognition (verbo, sustantivo o adjetivo + entidades)
`wget --post-file path/al/archivo/entrada 'ipservidorconcorenlp:9000/?properties={"inputFormat": "text", "annotators": "tokenize,ssplit,pos,ner", "outputFormat":"json"}' -O path/al/archivo/salida`
