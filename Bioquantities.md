## Bioquantities (Values)

* BioQuantities are some constants or interesting values we can observe from data. For population models and experiments, this value can be for example, growth rate. In an epidemiological context could contain values related to the specific epidemic, for example, historically observed R0 values for different illnesses. This means that the attribute illness would need to be refactored into a more appropriate name.

* BioQuantities annotations are saved in the database as a string containing multiple annotations. This problem is the same as in model entities that contain annotation attributes. The BioQuantities are not sortable or filterable by the organism to which they belong.