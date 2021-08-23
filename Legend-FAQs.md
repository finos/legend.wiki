# Data Modeling
### Complex Data Types: Does Legend support common complex data types that can be utilized by many models?
Yes, Legend supports common complex data types. For  example, you can define a Money class that can be re-used by many models. How? Users can create a common project and depend on it (note: project dependencies are not yet fully open sourced).

### Common Classes: Does Legend support common classes that can be utilized by many models? 
Yes, Legend supports common classes. See also question 1.a. Users can group common classes into a single project and depend on it (note: project dependencies are not yet fully open sourced). 

### Regular Expression matches: How do we add a regular expression check for a constraint? Example I want the property to be nonemptystring allowing only alpha & numeric.
This would be handled via the matches function in Legend PURE. It is not yet open sourced.

### Uniqueness constraint: Is there any existing function that can be used to implement the uniqueness constraint on a model parameter? Can you share an example of how it could be used? 
Constraint syntax: uniqueEmployee: $this.employee->size() == $this.employee->distinct()->size()
[Pending link to showcase model]

### Re-usable constraints: How and where should I build reusable constraints to optimize the Modeling experience? For example, if all of my string properties are to be validated a certain way,  how do I create reusable functions & reuse them?
Legend allows you to write constraints on classes that can be re-used. For example, if you  define the constraint on "Money" class that the quantity must be greater than zero, then that constraint is checked when you perform queries on top of the "Money" class.
Is is not possible to apply constraints on the primitive data types (e.g. string, number). The Legend team is looking into adding this feature. As a workaround, users can create a non-primitive class that resembles the primitive class. 

### Does Legend support tagging enterprise data models classes as URI (Uniform Resource Identifier)?
Yes, via Profiles which can be used to create and add stereotypes (=labels) and tagged values (=free-text additions) to build metadata extensions to your data models.

### Does Legend allow you to express mutually exclusive classes/sub types? For example class1 "Married Person" and class2 "Unmarried Person".
This is not supported. However, Legend does allow you to express this exclusivity via constraints.  

### What are some general best practices for setting up the project structure in Legend for larger organizations?
This very much depends on how the organization wants to manage their data models. It may be recommended setting up projects along data domains with versioned dependencies between them. This facilitates change management. Legend supports workspaces for developers to implement features, but all changes are merged back to the master branch and releases are driven by the master.

# Sharing of Data Models
### Does Legend generate draft-07 Json schema from PDM
Yes, you have to be in the root class to be able to generate JSON Schema but as a user in the UI, you can simply click on the top right hand corner where it says FORM to produce any schema formats such as JSON, Protobuf, etc. You can also perform the same action via a Service call to SDLC & Legend Engine

### Can data models be shared in a read-only format?
Yes, this is supported but users need to be added to the underlying GitLab project for authorization. Sharing diagrams as an endpoint/url is not supported but the data model as a whole is.

# Diagram
### Does the diagram view support creating different colors or line formats to make the data model easier to read?
Not yet, but we will likely add in the future.

### What improvements are planned for he Diagram view in Legend Studio?
We just reworked the diagram editor. You now interact with the diagram more intuitively and can directly create property, class, inheritance relationship in the diagram. 

# Model import/export
### Is their ability to export the list of attributes in a data model with their types, definitions etc.?
Legend allows exporting to a number of formats such as JSON Schema, Protobuf & AVRO but CSV or XLS is not yet supported. 

### Does Legend support importing JSON schema?
There are two formats supported by the Model Loader: Entity and Pure Protocol, JSON schemas are not currently fully supported (Legend team is working on it). Of the two, the Entity format is the most appropriate for model migration here since it is Pure agnostic and simpler. Examples of the Entity format may be created in Studio by selecting 'JSON' when viewing a model (in Forms mode), the result is wrapped in "content" element along with a "classifierPath".

# Model-to-Model Mappings
### Can we define a mapping between multiple source models to one target data model?
Yes, this is possible via the union operation. Please see example in the Legend showcase project (#4) [link to be added].
