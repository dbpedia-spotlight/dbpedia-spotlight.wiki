This is a guide, how to run Apache Pig in local mode.

## Change index_db.sh

I have added following line to index_db.sh before the pig scripts are called

    export PIG_HEAPSIZE="8096"

## Change pig script names_and_entities.pig

I have added following lines to names_and_entities.pig

    +SET hadoop.tmp.dir '/data/tmp/hadoop-reinhard'
    +%default JAVA_XMX 4g
    +SET mapreduce.map.java.opts -Xmx$JAVA_XMX
    +SET mapreduce.reduce.java.opts -Xmx$JAVA_XMX
    +
    +-- SET io.sort.mb 1024
    +SET mapred.child.java.opts '-Xmx8096m';
