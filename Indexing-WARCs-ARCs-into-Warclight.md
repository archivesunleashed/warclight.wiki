## Introduction

Now that you have your [WarcLight application up and running](https://github.com/archivesunleashed/warclight/wiki/Creating,-installing,-and-running-your-WarcLight-application), we need to index data into it.

## Requirements

You'll need Java 8 to run [webarchive-discovery](https://github.com/ukwa/webarchive-discovery). You can compile it from source (`mvn clean install`) or use the pre-compiled jar available [here](http://alpha.library.yorku.ca/warc-indexer-3.0.0-SNAPSHOT-jar-with-dependencies.jar). The pre-compiled jar used the Web Archives for Historical Research fork of the project that allows for three extra fields to be indexed; `institution`, `collection_name`, and `collection_number`. We hope to get this functionality into [webarchive-discovery](https://github.com/ukwa/webarchive-discovery).

You'll also need a directory or directories of WARCs/ARCs.

## Indexing

You can point [webarchive-discovery](https://github.com/ukwa/webarchive-discovery) at a directory of WARCs/ARCs. Let's use the example of the #WomensMarch crawl. The `-i`, `-n`, and `-u` options are for `institution`, `collection_name`, and `collection_number`.

```
$ java  -jar /path/to/warc-indexer.jar -i "Web Archives for Historical Research" -n "#WomensMarch" -u "54321" -s http://localhost:8983/solr/blacklight-core /path/to/WomensMarch/warcs/*.gz
```

**Note**: If you are indexing a large number of WARCs/ARCs and need a different `tmp` path than `/tmp` you can set that with `-Djava.io.tmpdir=/tmp`.

The output should look like:

```
2017-08-20 15:55:43 INFO  WARCIndexer:170 - Extract text = true
2017-08-20 15:55:43 INFO  WARCIndexer:173 - Store text = true
2017-08-20 15:55:43 INFO  WARCIndexer:175 - hashUrlId = false
2017-08-20 15:55:43 INFO  WARCIndexer:218 - Hashing & Caching thresholds are: < 10485760 in memory, < 104857600 on disk.
2017-08-20 15:55:43 INFO  WARCIndexer:221 - Setting up analysers...
2017-08-20 15:55:43 INFO  WARCPayloadAnalysers:81 - first_bytes config: false 32
2017-08-20 15:55:43 INFO  WARCPayloadAnalysers:89 - Image feature extraction = true
2017-08-20 15:55:44 WARN  ImageParser:74 - JBIG2ImageReader not loaded. jbig2 files will be ignored
2017-08-20 15:55:45 INFO  TikaExtractor:118 - Config: MIME exclude list: [x-tar, x-gzip, bz, lz, compress, zip, javascript, css, octet-stream]
2017-08-20 15:55:45 INFO  TikaExtractor:121 - Config: Parser timeout (ms) 300000
2017-08-20 15:55:45 INFO  TikaExtractor:124 - Config: Maximum length of text to extract (characters) 524288
2017-08-20 15:55:45 INFO  TikaExtractor:128 - Config: extractAllMetadata false
2017-08-20 15:55:45 INFO  TikaExtractor:131 - Config: useBoilerpipe false
2017-08-20 15:55:45 INFO  HTMLAnalyser:67 - HTML - Extract resource links false
2017-08-20 15:55:45 INFO  HTMLAnalyser:69 - HTML - Extract host links true
2017-08-20 15:55:45 INFO  HTMLAnalyser:71 - HTML - Extract domain links true
2017-08-20 15:55:45 INFO  HTMLAnalyser:73 - HTML - Extract elements used true
2017-08-20 15:55:45 INFO  ImageAnalyser:70 - Image - detect faces = true
2017-08-20 15:55:45 INFO  ImageAnalyser:72 - Image - max size in bytes 1048576
2017-08-20 15:55:45 INFO  ImageAnalyser:75 - Image sample rate 0.1
2017-08-20 15:55:45 INFO  FaceDetectionParser:86 - Face detection enabled.
2017-08-20 15:55:45 INFO  FaceDetectionParser:88 - Dominant colour extraction enabled.
2017-08-20 15:55:45 INFO  ARCNameAnalyser:93 - Added 1 ARCName rules
2017-08-20 15:55:45 INFO  LanguageAnalyser:65 - Constructed language analyzer with enabled = true
2017-08-20 15:55:45 INFO  WARCIndexer:226 - Initialisation of WARCIndexer complete.
Parsing Archive File [1/5]:spec/fixtures/warcs/2013-steacie-hackfest-2015_01_13.warc.gz
2017-08-20 15:55:47 INFO  Instrument:155 - Performance statistics
WARCIndexerCommand.main#total(#=0, time=0.00ms, avg=0.00#/ms 0.00ms/#, 0.00%)
  WARCIndexerCommand.parseWarcFiles#docdelivery(#=29, time=0.30ms, avg=95.99#/ms 0.01ms/#, 0.02%)
  WARCIndexerCommand.parseWarcFiles#startup(#=1, time=2063.92ms, avg=0.00#/ms 2063.92ms/#, 103.08%)
  WARCIndexerCommand.commit#success(#=1, time=59.45ms, avg=0.02#/ms 59.45ms/#, 2.97%)
  WARCIndexerCommand.parseWarcFiles#fullarcprocess(#=1, time=4065.47ms, avg=0.00#/ms 4065.47ms/#, 203.02%)
  WARCIndexerCommand.parseWarcFiles#solrdocCreation(#=104, time=1921.83ms, avg=0.05#/ms 18.48ms/#, 95.97%)
    WARCIndexer.extract#total(#=29, time=1888.90ms, avg=0.02#/ms 65.13ms/#, 94.32%)
      TextAnalyzers#total(#=29, time=45.49ms, avg=0.64#/ms 1.57ms/#, 2.27%)
        PostcodeAnalyzer(#=15, time=1.49ms, avg=10.06#/ms 0.10ms/#, 0.07%)
        LanguageAnalyzer#total(#=15, time=30.61ms, avg=0.49#/ms 2.04ms/#, 1.53%)
        FuzzyHashAnalyzer(#=15, time=13.23ms, avg=1.13#/ms 0.88ms/#, 0.66%)
      WARCIndexer.extract#hashstreamwrap(#=29, time=7.09ms, avg=4.09#/ms 0.24ms/#, 0.35%)
      WARCIndexer.extract#analyzetikainput(#=29, time=1483.87ms, avg=0.02#/ms 51.17ms/#, 74.08%)
        WARCPayloadAnalyzers.analyze#total(#=29, time=1483.74ms, avg=0.02#/ms 51.16ms/#, 74.07%)
          WARCPayloadAnalyzers.analyze#firstbytes(#=29, time=1.66ms, avg=17.43#/ms 0.06ms/#, 0.08%)
          ARCNameAnalyzer.analyze(#=29, time=0.23ms, avg=125.36#/ms 0.01ms/#, 0.01%)
          WARCPayloadAnalyzers.analyze#arcname(#=29, time=0.28ms, avg=105.38#/ms 0.01ms/#, 0.01%)
          WARCPayloadAnalyzers.analyze#tikasolrextract(#=29, time=1288.77ms, avg=0.02#/ms 44.44ms/#, 64.33%)
            TikaExtractor.extract#detect(#=29, time=71.84ms, avg=0.40#/ms 2.48ms/#, 3.59%)
            TikaExtractor.extract#extract(#=28, time=12.95ms, avg=2.16#/ms 0.46ms/#, 0.65%)
            TikaExtractor.extract#parse(#=28, time=1199.69ms, avg=0.02#/ms 42.85ms/#, 59.88%)
          WARCPayloadAnalyzers.analyze#droid(#=29, time=78.18ms, avg=0.37#/ms 2.70ms/#, 3.90%)
          HTMLAnalyzer.analyze#total(#=19, time=114.46ms, avg=0.17#/ms 6.02ms/#, 5.71%)
            HTMLAnalyzer.analyze#parser(#=19, time=67.40ms, avg=0.28#/ms 3.55ms/#, 3.36%)
              HtmlFeatureParser.parse#jsoupparse(#=19, time=53.73ms, avg=0.35#/ms 2.83ms/#, 2.68%)
              HtmlFeatureParser.parse#featureextract(#=19, time=10.12ms, avg=1.88#/ms 0.53ms/#, 0.51%)
      WARCIndexer.extract#archeaders(#=33, time=180.69ms, avg=0.18#/ms 5.48ms/#, 9.02%)
SolrRecord.removeControlCharacters#total(#=2701, time=22.53ms, avg=119.90#/ms 0.01ms/#, 1.12%)
  SolrRecord.sanitiseUTF8(#=2701, time=10.47ms, avg=258.08#/ms 0.00ms/#, 0.52%)
Parsing Archive File [2/5]:spec/fixtures/warcs/YULEARN-2014_12_10.warc.gz
2017-08-20 15:55:54 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:54 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:54 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:54 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:55 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:55 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:55 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:55 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:55 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:55 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:55 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:55 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:55 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:55 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:56 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:56 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:56 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:56 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:58 WARN  PhaseInterceptorChain:452 - Interceptor for {http://localhost:8080/processHeaderDocument}WebClient has thrown exception, unwinding now
org.apache.cxf.interceptor.Fault: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:116)
	at org.apache.cxf.endpoint.UpfrontConduitSelector.selectConduit(UpfrontConduitSelector.java:77)
	at org.apache.cxf.message.ExchangeImpl.getConduit(ExchangeImpl.java:160)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.getConduit(MessageSenderInterceptor.java:71)
	at org.apache.cxf.interceptor.MessageSenderInterceptor.handleMessage(MessageSenderInterceptor.java:46)
	at org.apache.cxf.phase.PhaseInterceptorChain.doIntercept(PhaseInterceptorChain.java:307)
	at org.apache.cxf.jaxrs.client.AbstractClient.doRunInterceptorChain(AbstractClient.java:671)
	at org.apache.cxf.jaxrs.client.WebClient.doChainedInvocation(WebClient.java:1100)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:897)
	at org.apache.cxf.jaxrs.client.WebClient.doInvoke(WebClient.java:868)
	at org.apache.cxf.jaxrs.client.WebClient.invoke(WebClient.java:334)
	at org.apache.cxf.jaxrs.client.WebClient.post(WebClient.java:343)
	at org.apache.tika.parser.journal.GrobidRESTParser.parse(GrobidRESTParser.java:83)
	at org.apache.tika.parser.journal.JournalParser.parse(JournalParser.java:60)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.CompositeParser.parse(CompositeParser.java:280)
	at org.apache.tika.parser.AutoDetectParser.parse(AutoDetectParser.java:135)
	at uk.bl.wa.solr.TikaExtractor$ParseRunner.run(TikaExtractor.java:429)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.apache.cxf.BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
	at org.apache.cxf.bus.managers.ConduitInitiatorManagerImpl.getConduitInitiator(ConduitInitiatorManagerImpl.java:110)
	at org.apache.cxf.endpoint.AbstractConduitSelector.getSelectedConduit(AbstractConduitSelector.java:105)
	... 18 more
2017-08-20 15:55:58 ERROR TikaExtractor:437 - ParseRunner.run() Exception: BusException: No conduit initiator was found for the namespace http://cxf.apache.org/transports/http.
2017-08-20 15:55:58 INFO  Instrument:155 - Performance statistics
WARCIndexerCommand.main#total(#=0, time=0.00ms, avg=0.00#/ms 0.00ms/#, 0.00%)
  WARCIndexerCommand.parseWarcFiles#docdelivery(#=122, time=194.05ms, avg=0.63#/ms 1.59ms/#, 1.45%)
    WARCIndexerCommanc.checkSubmission#solradd(#=2, time=192.98ms, avg=0.01#/ms 96.49ms/#, 1.45%)
  WARCIndexerCommand.parseWarcFiles#startup(#=1, time=2063.92ms, avg=0.00#/ms 2063.92ms/#, 15.46%)
  WARCIndexerCommand.commit#success(#=2, time=63.47ms, avg=0.03#/ms 31.73ms/#, 0.48%)
  WARCIndexerCommand.parseWarcFiles#fullarcprocess(#=2, time=19475.00ms, avg=0.00#/ms 9737.50ms/#, 145.92%)
  WARCIndexerCommand.parseWarcFiles#solrdocCreation(#=425, time=13053.17ms, avg=0.03#/ms 30.71ms/#, 97.80%)
    WARCIndexer.extract#total(#=122, time=12969.96ms, avg=0.01#/ms 106.31ms/#, 97.18%)
      TextAnalyzers#total(#=122, time=89.02ms, avg=1.37#/ms 0.73ms/#, 0.67%)
        PostcodeAnalyzer(#=71, time=3.19ms, avg=22.24#/ms 0.04ms/#, 0.02%)
        LanguageAnalyzer#total(#=71, time=61.49ms, avg=1.15#/ms 0.87ms/#, 0.46%)
        FuzzyHashAnalyzer(#=71, time=23.80ms, avg=2.98#/ms 0.34ms/#, 0.18%)
      WARCIndexer.extract#hashstreamwrap(#=122, time=129.84ms, avg=0.94#/ms 1.06ms/#, 0.97%)
      WARCIndexer.extract#analyzetikainput(#=122, time=12335.82ms, avg=0.01#/ms 101.11ms/#, 92.43%)
        WARCPayloadAnalyzers.analyze#total(#=122, time=12335.34ms, avg=0.01#/ms 101.11ms/#, 92.42%)
          WARCPayloadAnalyzers.analyze#firstbytes(#=122, time=5.99ms, avg=20.36#/ms 0.05ms/#, 0.04%)
          ARCNameAnalyzer.analyze(#=122, time=0.83ms, avg=147.02#/ms 0.01ms/#, 0.01%)
          WARCPayloadAnalyzers.analyze#arcname(#=122, time=0.97ms, avg=126.01#/ms 0.01ms/#, 0.01%)
          WARCPayloadAnalyzers.analyze#tikasolrextract(#=122, time=6906.46ms, avg=0.02#/ms 56.61ms/#, 51.75%)
            TikaExtractor.extract#detect(#=122, time=191.49ms, avg=0.64#/ms 1.57ms/#, 1.43%)
            TikaExtractor.extract#extract(#=121, time=37.58ms, avg=3.22#/ms 0.31ms/#, 0.28%)
            TikaExtractor.extract#parse(#=121, time=6662.35ms, avg=0.02#/ms 55.06ms/#, 49.92%)
          ImageAnalyzer.analyze#facesanddominant(#=2, time=185.99ms, avg=0.01#/ms 92.99ms/#, 1.39%)
          WARCPayloadAnalyzers.analyze#droid(#=122, time=2609.33ms, avg=0.05#/ms 21.39ms/#, 19.55%)
          HTMLAnalyzer.analyze#total(#=72, time=302.46ms, avg=0.24#/ms 4.20ms/#, 2.27%)
            HTMLAnalyzer.analyze#parser(#=72, time=170.24ms, avg=0.42#/ms 2.36ms/#, 1.28%)
              HtmlFeatureParser.parse#jsoupparse(#=72, time=127.54ms, avg=0.56#/ms 1.77ms/#, 0.96%)
              HtmlFeatureParser.parse#featureextract(#=72, time=30.46ms, avg=2.36#/ms 0.42ms/#, 0.23%)
          PDFAnalyzer.analyze(#=10, time=2322.97ms, avg=0.00#/ms 232.30ms/#, 17.40%)
      WARCIndexer.extract#archeaders(#=139, time=214.10ms, avg=0.65#/ms 1.54ms/#, 1.60%)
SolrRecord.removeControlCharacters#total(#=12228, time=54.48ms, avg=224.46#/ms 0.00ms/#, 0.41%)
  SolrRecord.sanitiseUTF8(#=12228, time=21.51ms, avg=568.58#/ms 0.00ms/#, 0.16%)
Parsing Archive File [3/5]:spec/fixtures/warcs/etig-2014_08_13.warc.gz
2017-08-20 15:56:16 INFO  Instrument:155 - Performance statistics
WARCIndexerCommand.main#total(#=0, time=0.00ms, avg=0.00#/ms 0.00ms/#, 0.00%)
  WARCIndexerCommand.parseWarcFiles#docdelivery(#=327, time=421.38ms, avg=0.78#/ms 1.29ms/#, 1.35%)
    WARCIndexerCommanc.checkSubmission#solradd(#=6, time=419.04ms, avg=0.01#/ms 69.84ms/#, 1.34%)
  WARCIndexerCommand.parseWarcFiles#startup(#=1, time=2063.92ms, avg=0.00#/ms 2063.92ms/#, 6.60%)
  WARCIndexerCommand.commit#success(#=3, time=266.47ms, avg=0.01#/ms 88.82ms/#, 0.85%)
  WARCIndexerCommand.parseWarcFiles#fullarcprocess(#=3, time=52805.87ms, avg=0.00#/ms 17601.96ms/#, 168.89%)
  WARCIndexerCommand.parseWarcFiles#solrdocCreation(#=1227, time=30526.07ms, avg=0.04#/ms 24.88ms/#, 97.63%)
    WARCIndexer.extract#total(#=327, time=30331.49ms, avg=0.01#/ms 92.76ms/#, 97.01%)
      TextAnalyzers#total(#=327, time=252.50ms, avg=1.30#/ms 0.77ms/#, 0.81%)
        PostcodeAnalyzer(#=218, time=16.48ms, avg=13.23#/ms 0.08ms/#, 0.05%)
        LanguageAnalyzer#total(#=218, time=150.47ms, avg=1.45#/ms 0.69ms/#, 0.48%)
        FuzzyHashAnalyzer(#=218, time=84.02ms, avg=2.59#/ms 0.39ms/#, 0.27%)
      WARCIndexer.extract#hashstreamwrap(#=327, time=172.74ms, avg=1.89#/ms 0.53ms/#, 0.55%)
      WARCIndexer.extract#analyzetikainput(#=327, time=29368.92ms, avg=0.01#/ms 89.81ms/#, 93.93%)
        WARCPayloadAnalyzers.analyze#total(#=327, time=29367.91ms, avg=0.01#/ms 89.81ms/#, 93.92%)
          WARCPayloadAnalyzers.analyze#firstbytes(#=327, time=8.49ms, avg=38.50#/ms 0.03ms/#, 0.03%)
          ARCNameAnalyzer.analyze(#=327, time=2.16ms, avg=151.37#/ms 0.01ms/#, 0.01%)
          XMLAnalyzer.analyze(#=4, time=3.32ms, avg=1.20#/ms 0.83ms/#, 0.01%)
          WARCPayloadAnalyzers.analyze#arcname(#=327, time=2.59ms, avg=126.48#/ms 0.01ms/#, 0.01%)
          WARCPayloadAnalyzers.analyze#tikasolrextract(#=327, time=22927.10ms, avg=0.01#/ms 70.11ms/#, 73.33%)
            TikaExtractor.extract#detect(#=327, time=462.68ms, avg=0.71#/ms 1.41ms/#, 1.48%)
            TikaExtractor.extract#extract(#=324, time=96.52ms, avg=3.36#/ms 0.30ms/#, 0.31%)
            TikaExtractor.extract#parse(#=324, time=22341.48ms, avg=0.01#/ms 68.96ms/#, 71.45%)
          ImageAnalyzer.analyze#facesanddominant(#=6, time=419.72ms, avg=0.01#/ms 69.95ms/#, 1.34%)
          WARCPayloadAnalyzers.analyze#droid(#=327, time=3123.16ms, avg=0.10#/ms 9.55ms/#, 9.99%)
          HTMLAnalyzer.analyze#total(#=189, time=558.19ms, avg=0.34#/ms 2.95ms/#, 1.79%)
            HTMLAnalyzer.analyze#parser(#=189, time=297.65ms, avg=0.63#/ms 1.57ms/#, 0.95%)
              HtmlFeatureParser.parse#jsoupparse(#=189, time=205.68ms, avg=0.92#/ms 1.09ms/#, 0.66%)
              HtmlFeatureParser.parse#featureextract(#=189, time=61.11ms, avg=3.09#/ms 0.32ms/#, 0.20%)
          PDFAnalyzer.analyze(#=10, time=2322.97ms, avg=0.00#/ms 232.30ms/#, 7.43%)
      WARCIndexer.extract#archeaders(#=390, time=280.62ms, avg=1.39#/ms 0.72ms/#, 0.90%)
SolrRecord.removeControlCharacters#total(#=36400, time=144.05ms, avg=252.68#/ms 0.00ms/#, 0.46%)
  SolrRecord.sanitiseUTF8(#=36400, time=51.78ms, avg=702.98#/ms 0.00ms/#, 0.17%)
Parsing Archive File [4/5]:spec/fixtures/warcs/library_research_roadmap-2014_11_28.warc.gz
2017-08-20 15:57:39 INFO  Instrument:155 - Performance statistics
WARCIndexerCommand.main#total(#=0, time=0.00ms, avg=0.00#/ms 0.00ms/#, 0.00%)
  WARCIndexerCommand.parseWarcFiles#docdelivery(#=834, time=572.90ms, avg=1.46#/ms 0.69ms/#, 0.50%)
    WARCIndexerCommanc.checkSubmission#solradd(#=16, time=567.82ms, avg=0.03#/ms 35.49ms/#, 0.50%)
  WARCIndexerCommand.parseWarcFiles#startup(#=1, time=2063.92ms, avg=0.00#/ms 2063.92ms/#, 1.82%)
  WARCIndexerCommand.commit#success(#=4, time=271.89ms, avg=0.01#/ms 67.97ms/#, 0.24%)
  WARCIndexerCommand.parseWarcFiles#fullarcprocess(#=4, time=168327.98ms, avg=0.00#/ms 42082.00ms/#, 148.36%)
  WARCIndexerCommand.parseWarcFiles#solrdocCreation(#=2774, time=112536.66ms, avg=0.02#/ms 40.57ms/#, 99.19%)
    WARCIndexer.extract#total(#=834, time=112185.09ms, avg=0.01#/ms 134.51ms/#, 98.88%)
      TextAnalyzers#total(#=834, time=337.66ms, avg=2.47#/ms 0.40ms/#, 0.30%)
        PostcodeAnalyzer(#=377, time=20.59ms, avg=18.31#/ms 0.05ms/#, 0.02%)
        LanguageAnalyzer#total(#=377, time=210.36ms, avg=1.79#/ms 0.56ms/#, 0.19%)
        FuzzyHashAnalyzer(#=377, time=104.38ms, avg=3.61#/ms 0.28ms/#, 0.09%)
      WARCIndexer.extract#hashstreamwrap(#=834, time=246.45ms, avg=3.38#/ms 0.30ms/#, 0.22%)
      WARCIndexer.extract#analyzetikainput(#=834, time=110874.03ms, avg=0.01#/ms 132.94ms/#, 97.72%)
        WARCPayloadAnalyzers.analyze#total(#=834, time=110872.03ms, avg=0.01#/ms 132.94ms/#, 97.72%)
          WARCPayloadAnalyzers.analyze#firstbytes(#=834, time=12.28ms, avg=67.94#/ms 0.01ms/#, 0.01%)
          ARCNameAnalyzer.analyze(#=834, time=4.55ms, avg=183.30#/ms 0.01ms/#, 0.00%)
          XMLAnalyzer.analyze(#=4, time=3.32ms, avg=1.20#/ms 0.83ms/#, 0.00%)
          WARCPayloadAnalyzers.analyze#arcname(#=834, time=5.26ms, avg=158.66#/ms 0.01ms/#, 0.00%)
          WARCPayloadAnalyzers.analyze#tikasolrextract(#=834, time=98759.51ms, avg=0.01#/ms 118.42ms/#, 87.04%)
            TikaExtractor.extract#detect(#=834, time=939.84ms, avg=0.89#/ms 1.13ms/#, 0.83%)
            TikaExtractor.extract#extract(#=830, time=121.69ms, avg=6.82#/ms 0.15ms/#, 0.11%)
            TikaExtractor.extract#parse(#=830, time=97648.50ms, avg=0.01#/ms 117.65ms/#, 86.06%)
          ImageAnalyzer.analyze#facesanddominant(#=48, time=4847.75ms, avg=0.01#/ms 100.99ms/#, 4.27%)
          WARCPayloadAnalyzers.analyze#droid(#=834, time=4228.84ms, avg=0.20#/ms 5.07ms/#, 3.73%)
          HTMLAnalyzer.analyze#total(#=331, time=686.72ms, avg=0.48#/ms 2.07ms/#, 0.61%)
            HTMLAnalyzer.analyze#parser(#=331, time=378.35ms, avg=0.87#/ms 1.14ms/#, 0.33%)
              HtmlFeatureParser.parse#jsoupparse(#=331, time=238.63ms, avg=1.39#/ms 0.72ms/#, 0.21%)
              HtmlFeatureParser.parse#featureextract(#=331, time=85.76ms, avg=3.86#/ms 0.26ms/#, 0.08%)
          PDFAnalyzer.analyze(#=10, time=2322.97ms, avg=0.00#/ms 232.30ms/#, 2.05%)
      WARCIndexer.extract#archeaders(#=905, time=382.67ms, avg=2.36#/ms 0.42ms/#, 0.34%)
SolrRecord.removeControlCharacters#total(#=75135, time=205.80ms, avg=365.09#/ms 0.00ms/#, 0.18%)
  SolrRecord.sanitiseUTF8(#=75135, time=68.45ms, avg=1097.70#/ms 0.00ms/#, 0.06%)
Parsing Archive File [5/5]:spec/fixtures/warcs/test.warc.gz
WARC Indexer Finished in 115.69 seconds.
2017-08-20 15:57:39 INFO  Instrument:155 - Performance statistics
WARCIndexerCommand.main#total(#=1, time=115692.75ms, avg=0.00#/ms 115692.75ms/#, 101.82%)
  WARCIndexerCommand.parseWarcFiles#docdelivery(#=835, time=572.91ms, avg=1.46#/ms 0.69ms/#, 0.50%)
    WARCIndexerCommanc.checkSubmission#solradd(#=17, time=578.41ms, avg=0.03#/ms 34.02ms/#, 0.51%)
  WARCIndexerCommand.parseWarcFiles#startup(#=1, time=2063.92ms, avg=0.00#/ms 2063.92ms/#, 1.82%)
  WARCIndexerCommand.commit#success(#=6, time=417.08ms, avg=0.01#/ms 69.51ms/#, 0.37%)
  WARCIndexerCommand.parseWarcFiles#fullarcprocess(#=5, time=283946.96ms, avg=0.00#/ms 56789.39ms/#, 249.90%)
  WARCIndexerCommand.parseWarcFiles#solrdocCreation(#=2780, time=112545.97ms, avg=0.02#/ms 40.48ms/#, 99.05%)
    WARCIndexer.extract#total(#=835, time=112193.47ms, avg=0.01#/ms 134.36ms/#, 98.74%)
      TextAnalyzers#total(#=835, time=338.00ms, avg=2.47#/ms 0.40ms/#, 0.30%)
        PostcodeAnalyzer(#=378, time=20.60ms, avg=18.35#/ms 0.05ms/#, 0.02%)
        LanguageAnalyzer#total(#=378, time=210.62ms, avg=1.79#/ms 0.56ms/#, 0.19%)
        FuzzyHashAnalyzer(#=378, time=104.44ms, avg=3.62#/ms 0.28ms/#, 0.09%)
      WARCIndexer.extract#hashstreamwrap(#=835, time=246.52ms, avg=3.39#/ms 0.30ms/#, 0.22%)
      WARCIndexer.extract#analyzetikainput(#=835, time=110881.40ms, avg=0.01#/ms 132.79ms/#, 97.58%)
        WARCPayloadAnalyzers.analyze#total(#=835, time=110879.40ms, avg=0.01#/ms 132.79ms/#, 97.58%)
          WARCPayloadAnalyzers.analyze#firstbytes(#=835, time=12.28ms, avg=67.99#/ms 0.01ms/#, 0.01%)
          ARCNameAnalyzer.analyze(#=835, time=4.55ms, avg=183.39#/ms 0.01ms/#, 0.00%)
          XMLAnalyzer.analyze(#=4, time=3.32ms, avg=1.20#/ms 0.83ms/#, 0.00%)
          WARCPayloadAnalyzers.analyze#arcname(#=835, time=5.26ms, avg=158.73#/ms 0.01ms/#, 0.00%)
          WARCPayloadAnalyzers.analyze#tikasolrextract(#=835, time=98764.71ms, avg=0.01#/ms 118.28ms/#, 86.92%)
            TikaExtractor.extract#detect(#=835, time=942.17ms, avg=0.89#/ms 1.13ms/#, 0.83%)
            TikaExtractor.extract#extract(#=831, time=121.76ms, avg=6.82#/ms 0.15ms/#, 0.11%)
            TikaExtractor.extract#parse(#=831, time=97651.26ms, avg=0.01#/ms 117.51ms/#, 85.94%)
          ImageAnalyzer.analyze#facesanddominant(#=48, time=4847.75ms, avg=0.01#/ms 100.99ms/#, 4.27%)
          WARCPayloadAnalyzers.analyze#droid(#=835, time=4230.47ms, avg=0.20#/ms 5.07ms/#, 3.72%)
          HTMLAnalyzer.analyze#total(#=332, time=687.24ms, avg=0.48#/ms 2.07ms/#, 0.60%)
            HTMLAnalyzer.analyze#parser(#=332, time=378.68ms, avg=0.88#/ms 1.14ms/#, 0.33%)
              HtmlFeatureParser.parse#jsoupparse(#=332, time=238.73ms, avg=1.39#/ms 0.72ms/#, 0.21%)
              HtmlFeatureParser.parse#featureextract(#=332, time=85.80ms, avg=3.87#/ms 0.26ms/#, 0.08%)
          PDFAnalyzer.analyze(#=10, time=2322.97ms, avg=0.00#/ms 232.30ms/#, 2.04%)
      WARCIndexer.extract#archeaders(#=906, time=382.93ms, avg=2.37#/ms 0.42ms/#, 0.34%)
SolrRecord.removeControlCharacters#total(#=75260, time=206.01ms, avg=365.33#/ms 0.00ms/#, 0.18%)
  SolrRecord.sanitiseUTF8(#=75260, time=68.50ms, avg=1098.67#/ms 0.00ms/#, 0.06%)
```