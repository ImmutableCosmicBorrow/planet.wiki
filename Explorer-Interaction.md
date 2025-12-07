The interaction between the planet and Explorers is regulated by the common protocol. The Explorers' messages are handled by the planet as follows:

**Note**: The code can be found inside the `orchestrator` module, if not stated otherwise.

* `SupportedResourceRequest`: sends the list of supported resources to generate, which is of type `HashSet<BasicResourceType>`. The list contains only one resource, since our Planet is of type C
* `SupportedCombinationRequest` : sends the list of supported resources to combine, which is of type `HashSet<ComplexResourceType>`
* `AvailableEnergyCellRequest` : sends 1 if the energy cell of the planet is full, 0 otherwise. Cannot be more than 1 since our Planet is of type C
* `GenerateResourceRequest` : sends the requested resource if the Planet AI decides to fulfil the request and the energy cell is full, otherwise sends None
* `ComplexResourceRequest` : sends the requested complex resource if the Planet AI decides to fulfil the request and the energy cell is full, otherwise sends back an error with a String and the two basic resources sent by the explorer.

The behavior of `GenerateResourceRequest` and `CombineResourceRequest` depends on the configuration of the Planet AI, for more informations refer to [Ai Overview](https://github.com/ImmutableCosmicBorrow/planet/wiki/AI-Overview)