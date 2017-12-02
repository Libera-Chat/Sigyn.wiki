# Configuring Sigyn

As Sigyn is a Limnoria plugin, it is configured the same as any other plugin. It is assumed you have a decent knowledge of Limnoria syntax and capabilities before trying to do anything with Sigyn (after all, Sigyn has much more power than most plugins!)

Sigyn uses the `protected` capability to exempt users from various abuse types, so it is a good idea to run `defaultcapability remove protected` first. Exempting users per channel is done by making a new user, adding hostmasks you want exempted, and then giving it the #channel,protected capability.

# Global configuration values

### testing
Set `True` to enable kill and kline, otherwise just report in the log channel what Sigyn would have done

## Oper configuration
### operatorNick
The `nick` parameter of the `/oper nick password` ircd-seven command

### operatorPassword
The `password` parameter of the `/oper nick password` ircd-seven command. If both this and `operatorNick` are specified, the bot will automatically oper up on connect.

### klineDuration
Default kline duration (in minutes). Note that some types of abuses have different kline durations hardcoded (for now) into the code, and will not respect this value.

### klineMessage
Default kline message. Note that some types of abuses have different kline messages hardcoded (for now) into the code, and will not respect this value.

### killMessage
Default kill message.

### servicesChannel
Services log channel. Note that some features are specific to Atheme services, and will not work with other services packages

## Channel Logging
### logChannel
Channel where Sigyn logs all her actions. It's a good idea to voice or op her in the channel to avoid fakelag with a lot of notices, and probably a good idea to add `flood_exempt` to her auth block to avoid flooding off the network if she isn't opered.

### logNotice
Set `True` to send messages to the logChannel using NOTICE, `False` to send them using PRIVMSG

### announcePermit
If Sigyn sends more than this number of messages to the log channel in `announceLife` seconds, she will not send any more messages for `alertPeriod` seconds

### announceLife
Number of seconds that entries in the announcePermit queue are valid for.

### alertPeriod
Number of seconds between alerts of the same type in logChannel



## Open Proxy Monitoring
### opmChannel
Channel where the open proxy and dnsbl bots report to. Note this is specific to txopm output, hopm may or may not work.

### opmNicks
List of the nicks of the txopm bots you want Sigyn to watch for botwaves.

### opmPermit
Threshold of distinct txopm k-lines, anything above this number in `opmLife` seconds will trigger global defcon mode. Note that the IP addresses are deduped, if more than one bot reports the same IP, it will only be counted once.

### opmLife
Duration of txopm k-line queue.

## DroneBL
### droneblKey
DroneBL key for submitting spambots to the DroneBL

### droneblPatterns
List of patterns to trigger an automatic DroneBL addition

## Lag settings
### lagPermit
Threshold of Sigyn to server lag. If a server lags more than the specified number of seconds, Sigyn will automatically go into netsplit mode

### lagInterval
Number of seconds between lag checks, also used to garbage collect and clean up state.

### netsplitDuration
How many seconds netsplit mode is active for.

## SASL brute-force protection
### saslPermit
Threshold of SASL failed login attempts for a specific account in the queue

### saslLife
Number of seconds entries in the SASL failed login queue are active for

### saslDuration
Duration of dline

### saslMessage
dline message on SASL failed login attempts

## amsg
## amsgMinimum
Minimum length of text to consider it an amsg

## amsgPermit
Threshold for number of channels message is sent to

## amsgLife
Time in seconds that a particular message is held as a potential amsg

## amsgPercent
Percent of similarity between messages

## Misc.
### defcon
Default length in seconds of defcon mode.

### resolverTimeout
Seconds for DNS queries to timeout

### alertOnWideKline
Send message to logChannel if a kline hits more than this number of users

### ghostPermit
max number of ghost connections allowed