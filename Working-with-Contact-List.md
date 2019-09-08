bla


## Storing contact list

Key type `contact_list` intended to make ADAMANT apps more useful and comfortable for typical user. 

***
**NOTE** Get information about ADAMANT contact list at [AIP 7: Contacts List](https://aips.adamant.im/AIPS/aip-7)


### Saving nicknames

At ADAMANT KVS users can give nicknames to the ADAMANT accounts they chat with. At such case ADAMANT messanger create or upload transaction `type = 9` with `asset` = `state` and parameters:
`key` — `contact_list`
`value` — JSON-object with list of data at format: {`ADAMANT address`:`displayName`:{`nickname`}}
`type` — 0 (at ADAMANT blockchain)

### Saving confidation information 

Key `contact_list` also suits to save some other (different) information. At this way such information must be encrepted and presents at field `value` at format: 

* `message` — encrypted data
* `nonce` — encrypted nonce
