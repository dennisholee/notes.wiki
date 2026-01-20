https://www.mongodb.com/docs/manual/reference/change-events/update/#description

1. Identifying Removed Fields
Location: updateDescription.removedFields.
Format: An array of strings containing the names (or paths) of the fields that were deleted from the document.
Logic: If a field name appears in this array, it has been removed. 
2. Identifying Added vs. Modified Fields
Both added and modified fields appear in the updatedFields object. 
Location: updateDescription.updatedFields.
Format: A document (object) where keys are field paths and values are the new data.
Distinction Logic: To tell if a field was newly added or simply modified, you must compare it against the document's state before the update.
Added: The field exists in updatedFields but did not exist in the document's pre-image.
Modified: The field exists in updatedFields and already existed in the document's pre-image. 

```
 ChangeStreamOptions options = ChangeStreamOptions.builder()
    .returnFullDocumentBeforeChange()
    .build();

reactiveMongoTemplate.changeStream("Books", options, Document.class)
    .doOnNext(event - > {
        var raw = event.getRaw();

        switch (raw.getOperationType()) {
            case INSERT:
                System.out.println("New Data Added: " + event.getBody());
                break;

            case UPDATE:
                UpdateDescription desc = raw.getUpdateDescription();
                if (desc != null) {
                    // A. Identify ADDED or MODIFIED fields
                    BsonDocument updatedFields = desc.getUpdatedFields();
                    System.out.println("Added/Modified Fields: " + updatedFields);

                    // B. Identify REMOVED fields
                    if (desc.getRemovedFields() != null) {
                        System.out.println("Removed Fields: " + desc.getRemovedFields());
                    }
                }
                // C. Access the final state of the document
                System.out.println("Full Updated Doc: " + event.getBody());
                break;

            case DELETE:
                System.out.println("Document with ID " + raw.getDocumentKey() + " was removed.");
                break;
        }
    }).subscribe();
```