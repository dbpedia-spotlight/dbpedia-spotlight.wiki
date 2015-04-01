This is a guide, how to run Apache Pig in local mode.

## Change index_db.sh

I have added following line to index_db.sh before the pig scripts are called

    export PIG_HEAPSIZE="8096"
