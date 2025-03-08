# What is a DIGGS Instance?
A DIGGS instance is a structured XML document that follows the DIGGS schema. The document is typically stored as a computer file (with a .diggs or .xml extension) but can be generated and processed entirely in software.
# What Goes Into a DIGGS Instance?
A DIGGS instance consists of a hierarchical set of major objects, each representing different aspects of a geotechnical project:

documentInformation (Required) – Defines metadata like creation date, author, and version tracking​.

project – Represents the investigation or construction activity under which data is collected.

program – Organizes multiple projects under a broader initiative.

samplingFeature – Represents locations or objects from which geotechnical data is collected (e.g., boreholes, CPT soundings).

samplingActivity – Records actions taken to obtain samples, such as drilling or coring.
sample – Captures data on collected physical samples of soil, rock, or fluid.
observation – Stores subjective or categorical geotechnical observations (e.g., color, soil classification).
measurement – Contains numerical test results or monitoring data (e.g., SPT, CPT, Atterberg Limits).
constructionActivity – Logs construction-related activities like foundation installation or grouting.
group – Allows grouping of related objects for easier data organization​.
A DIGGS XML file follows a defined structure and must include a root element <Diggs> with necessary namespaces and schema references to ensure compliance with the DIGGS format​.

Would you like an example XML snippet to illustrate how these elements are structured?







