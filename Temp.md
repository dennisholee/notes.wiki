1. Create a flow with id "HelloWorld"
                2. Set "input" to "FlowInputChannel".
                3. Include the following steps for the flow:
                    Step 1:
                      * type "enricher"
                      * request channel "MyChannel1"
                      * set propertyMappings with the following key value pair:
                         - "foo": "bar"
                         - "baz": "quz"
                    Step 2:
                      * type "to"
                      * channel "MyChannel2"
                    Step 3:
                      * type "serviceActivator"
                      * bean "weatherService"
                      * method "getTemperature"