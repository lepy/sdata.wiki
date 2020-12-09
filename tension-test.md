h1 tension test


* https://pages.nist.gov/material-schema/Dataset/


```A Schema.org-based specification for a dataset in materials science and engineering.
Property 	Expected Type 	Description
Properties from Dataset
parameterControlled 	PropertyValue or
DefinedTerm 	The parameterControlled property can indicate one or more variables that are controlled in the activity associated with the Dataset, described using DefinedTerm or as PropertyValue consisting of identifier, value, and unit.
Properties from Dataset
distribution 	DataDownload 	A downloadable form of this dataset, at a specific location, in a specific DataFormat.
hasPart 	Dataset or
File or
MaterialProperty or
TabularDataPackage 	Indicates a resource that is part of this resource (in some sense). A dataset is often a logical grouping of files, material properties, tabular data packages, or other datasets.
includedInDataCatalog 	DataCatalog 	A data catalog which contains this dataset.
measurementTechnique 	DefinedTerm or
Instrument or
SoftwareApplication or
SoftwareSourceCode 	Indicates the simulation or measurement technique used in this Dataset. A type of measurement or simulation could be described with a DefinedTerm and the specific tool can be specified with Instrument, SoftwareApplication, or SoftwareSourceCode.
variableMeasured 	PropertyValue or
DefinedTerm 	The variableMeasured property can indicate one or more variables that are measured and reported in the Dataset, described using DefinedTerm or as PropertyValue consisting of identifier, value, and unit.
Properties from CreativeWork
about 	DefinedTerm or
Project 	The subject matter of the Dataset as defined by a defined term or realized via a project.
accountablePerson 	Person 	Specifies the Person that is legally accountable for the Dataset.
author 	Organization or
Person 	The author of this Dataset.
citation 	CreativeWork or
Text 	A citation or reference to another creative work, such as another publication, web page, scholarly article, etc.
comment 	Comment 	A comment or list of comments about this Dataset.
contributor 	Organization or
Person 	A secondary contributor to the Dataset.
copyrightHolder 	Organization or
Person 	The party holding the legal copyright to the Dataset.
creator 	Organization or
Person 	The creator/author of this Dataset. This is the same as the Author property.
dateCreated 	Date or
DateTime 	The date on which the Dataset was created.
dateModified 	Date or
DateTime 	The date on which the Dataset was modified.
datePublished 	Date or
DateTime 	The date on which the Dataset was published.
editor 	Person 	Specifies the Person who edited the Dataset.
funder 	Organization or
Person 	A person or organization that supports (sponsors) something through some kind of financial contribution.
isBasedOn 	Dataset or
File or
MaterialProperty or
TabularDataPackage or
URL 	A resource from which this work is derived or from which it is a modification or adaption. This can be used to establish provenance for derived data. This can be used to establish relationships between resources.
isPartOf 	Dataset or
File or
MaterialProperty or
TabularDataPackage 	Indicates an resource that this resource (in some sense), is part of. A dataset is often a logical grouping of files, material properties, tabular data packages, or other datasets.
keywords 	Text 	Keywords or tags used to describe the Dataset.
license 	URL or
CreativeWork 	A license document that applies to this Dataset, typically indicated by URL.
material 	Material 	Indicates the real or simulated material that this resource describes. Examples: When used in Dataset, the Dataset may result from the characterization of this material. When used in ProcessHistory, this is the resulting material created by the process.
materialExtent 	QuantitativeValue 	The quantity of the materials being described.
provider 	Organization or
Person 	The organization or person providing access to the Dataset.
publisher 	Organization or
Person 	The publisher of the Dataset.
Properties from Thing
alternateName 	Text 	An alias for the Dataset.
description 	Text 	A description of the Dataset.
identifier 	PropertyValue or
Text 	One or more identifers for the the Dataset.
name 	Text 	The name of the Dataset. ```