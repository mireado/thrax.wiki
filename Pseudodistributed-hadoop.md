Hadoop can also run in pseudo-distributed mode. It still runs on one machine, but multiple threads can run at the same time. This lets you take advantage of, say, one large multi-core machine to do extraction faster than in standalone mode. These instructions are adapted from the official apache quickstart guide [[here|http://hadoop.apache.org/common/docs/current/single_node_setup.html#PseudoDistributed]].

## Configuration

You should set some extra configuration parameters. In `$HADOOP/conf/core-site.xml`:

```xml
    <property>
        <name>fs.default.name</name>
        <value>hdfs://localhost:9000</value>
    </property>
```

In `$HADOOP/conf/hdfs-site.xml`:

```xml
    <property>
        <name>dfs.replications</name>
        <value>1</value>
    </property>
```

In `$HADOOP/conf/mapred-site.xml`:

```xml
    <property>
        <name>mapred.job.tracker</name>
        <value>localhost:9001</value>
    </property>
```

## Set up passphraseless ssh

`ssh-keygen -t dsa -P ''  -f ~/.ssh/id_dsa`

`cat ~/.ssh/id_dsa.pub >>~/.ssh/authorized_keys`

## Preparing the "grid"
Format the new filesystem:

`$HADOOP/bin/hadoop namenode -format`

Start the daemons:

`$HADOOP/bin/start-all.sh`

And now you're ready to run some hadoop jobs!
