Welcome to the ogc-geosparql wiki!

# Turtle formatting guidelines

With several people working on editing RDF files in Turtle format, some guidelines are needed to have consistent code.

## Annotation
* Full sentences start with a capital letter (and end with a period ?).
* Names of classes are capitalised.


## Definitions of terms
We use skos:definition for defintions of ontology terms. The following guidance is replicated from [this comment](https://github.com/opengeospatial/ogc-geosparql/issues/164#issuecomment-865670448):

The ISO/IEC directive has guidance about what constitutes a good definition - see [clause 16.5](https://www.iso.org/sites/directives/current/part2/index.xhtml#_idTextAnchor218), in particular 16.5.6:

* The definition shall be written in such a form that it can replace the term in its context. It shall not start with an article (“the”, “a”) nor end with a full stop.
* A definition shall not take the form of, or contain, a requirement.
* Only one definition per terminological entry is allowed. If a term is used to define more than one concept, a separate terminological entry shall be created for each concept and the domain shall be included in angle brackets before the definition. Circular definitions, which repeat the term being defined, are not allowed.

