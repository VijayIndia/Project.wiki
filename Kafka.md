|Thread Name||
|---|---|
|Heartbeat Thread|Kafka & Application are present in different machine, <br>so application's Kafka consumer heartbeat updates Kafka that its still active<br>As Polling Thread will take a lot of time, to consumer & process those msg , but Heartbeat will be sent very frequently<br>|
|Polling Thread|Polling Thread will poll msg|
|Session Timeout|This is used in both ways,<br> i)if heartbeat is not received by Kafka within session timeout time ,then Kafka controller will consider that consumer is dead<br> ii)if Kafka controller didn't provide response for that heartbeat, consumer will consider that Controller is down|
|Commiting Thread|This is async, consumer sends Commit request and we receive commit response|