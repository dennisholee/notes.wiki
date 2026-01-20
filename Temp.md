https://www.mongodb.com/docs/manual/reference/change-events/update/#description

```
reactiveMongoTemplate.changeStream("Books", options, Document.class)
            .doOnNext(event -> {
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