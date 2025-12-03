```
   public long markDeprecatedDocuments() {
        // 1. Define the $lookup stage to join with collectionB
        LookupOperation lookupOperation = LookupOperation.newLookup()
                .from("collectionB")
                .localField("_id")
                .foreignField("_id")
                .as("matches");

        // 2. Define the $match criteria to find documents not in B and not already deprecated
        // The criteria for the update itself is empty, as the pipeline handles the filtering.
        // We only use the criteria in the pipeline stage.
        MatchOperation matchOperation = Aggregation.match(
            new Criteria().andOperator(
                Criteria.where("matches").size(0), // No match in collectionB
                Criteria.where("status").ne("deprecated") // Status is not already deprecated
            )
        );

        // 3. Define the $set stage to update the status and date
        AggregationOperation setOperation = Aggregation.set("status").toValue("deprecated");
        AggregationOperation setDateOperation = Aggregation.set("deprecatedDate").toValue(new Date());


        // 4. Define the $unset stage to clean up the temporary field
        AggregationOperation unsetOperation = Aggregation.unset("matches");

        // 5. Create the AggregationUpdate instance with the pipeline stages
        AggregationUpdate aggregationUpdate = AggregationUpdate.update()
                .pipeline(lookupOperation, matchOperation, setOperation, setDateOperation, unsetOperation);
        
        // OR define all operations in a list:
        /*
        List<AggregationOperation> pipeline = Arrays.asList(
            lookupOperation,
            matchOperation,
            setOperation,
            setDateOperation,
            unsetOperation
        );
        AggregationUpdate aggregationUpdate = AggregationUpdate.from(pipeline);
        */

        // 6. Execute the updateMany operation
        // The first argument is an empty Query because the filtering is done in the aggregation pipeline itself.
        // The second argument is the AggregationUpdate object.
        // The third argument is the name of the collection to update ("collectionA")
        var result = mongoTemplate.updateMulti(new Query(), aggregationUpdate, "collectionA");

        return result.getModifiedCount();
    }
}
```