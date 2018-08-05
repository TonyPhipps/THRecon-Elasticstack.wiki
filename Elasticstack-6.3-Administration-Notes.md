### Monitoring

### View current listening ports
This is helpful when determining if stack services are listening properly.

`netstat -plntu`

### Monitor Filebeat
`tail -f /var/log/filebeat/filebeat`

### Monitor Logstash
`tail -f /var/log/logstash/logstash-plain.log`

### Troubleshooting

#### "Unindexed Fields Cannot be Searched"
If Kibana is giving this error on some fields, you may have modified the fields in somewhere else in the chain (beats, logstash, elastic, etc)

`Kibana > Management > Select Index > Click Refresh Fields button in top right`