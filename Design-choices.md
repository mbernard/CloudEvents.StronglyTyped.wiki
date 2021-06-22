## `dataContentType` and `dataSchema` are not present on the CloudEvent<T> object

`CloudEvent<T>` is considered a deserialized version of your cloud event; thus, those properties are no longer required as the `Data` property represents an in-memory object. If the event needs to be re-serialized, those values should be included on the non-generic CloudEvent before serializing with the formatter.