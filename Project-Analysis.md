Irritable bowel syndrome is a comorbidity of autistic spectrum condition. Parents of autistic children who report symptoms of IBS will get a referral to a gastroenterologist or a NHS dietician. They will then have to complete a food log table and a bowel movement chart and try to identify food triggers. This is problematic because: 

* The log and chart are paper based and so not shared between parents and nursery. 
* The parents and NHS staff visually identify triggers, and this is difficult as the dataset is multivariate. 
* Foods have composite ingredients which are obfuscated from the food log which means that the process of determining causation is difficult. 

### A computational solution 

This project aims to create a pseudo-anonymised online database that stores food choices and gastric symptoms of children with ASC. The project will then use unsupervised learning techniques to identify causation in the dataset. 

The problem of IBS in ASC seems to be computational in nature as: 

* The shared ASC diagnosis may mean that there is shared causation across a large dataset and computers are able to process large amounts of data quickly. 
* A mobile application would mean better tracking ad sharing of food intake and symptoms as parents would upload information directly into the online database as opposed to evaluating their own paper-based records in isolation. 
* A computer could look up ingredients lists of foods using an online API and so would be able to evaluate more granular data as a parent would not have the time to do this. 

# Stakeholders

| Stakeholder                  | Description | Needs | Justification |
|------------------------------|-------------|-------|---------------|
| Autistic Children | A person under the age of 13 who has a diagnosis of Autism and is referred to a gastroenterologist. | The insights from the solution will be used to adapt their diet to reduce issues such as diarrhoea and bloating. They need a list of foods they can’t eat. | Autistic children have poor enteroception and some are non-verbal. They are not always able to notice the links between food and their symptoms. |
| Parents and carers of autistic children | People who provide food for autistic children, such as nursery workers, parents, extended family etc. | They need to be able to record the food and symptoms. They need to be able to see a list of problem foods. | Autistic children may not be able to record this themselves. They also are unlikely to be making food choices, as parents typically shop for food. |
| Academics | Researchers in the field of autism. These might be people studying a PhD or on a research team at a university. | They need anonymised open access to the dataset. | This will allow them to do their own analysis on data and see further trends or correlations. This data is currently stored on paper sheets held by parents. |
