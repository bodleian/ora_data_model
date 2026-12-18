ORA DATA MODEL CONVENTIONS
==========================

## Field naming conventions

### Field levels

ORA fields can be defined as first-level (properties of a record), second level (properties of a record property),
or third-level (properties of a second level property). In JSON:

```
{ "first-level-property":"value",
  "another-first-level-property": 
    [{  "second-level-property": "value"
        "another-second-level-property": 
          [{  "third-level-property": "value" }]
    }]
}
```

An example from the ORA Data Model

```
{ 
  "title":"Title of the work",
  "contributors": 
    [{  "display_name": "First Contributor"
        "roles": 
          [{  "role_title": "Author",
              "role_order": 1 
          }]
      },
      { "display_name": "Second Contributor"
        "roles": 
          [{  "role_title": "Author",
              "role_order": 2 },
            { "role_title": "Depositor",
              "role_order": 1
    }]
  }]
}
```

## Field names in extended format

ORA field names can be given in extended format.

Extended format allows for a field name to indicate it's parent and grandparent fields.

Where a field is a second-level property, this is indicated by the parent first-level field,
a double underscore, and then the field name. For example, a contributor's last name
is indicated by the string `contributors__last_name`.

Third-level properties (i.e. properties of second level properties) have both
their ancestors separated by double underscores: `contributors__roles__role_title`.

The object properties themselves are specified in the data model spreadsheet.


## Field value conventions

Contents:
- Keys should NOT always be set
- Where a scalar value is not set
- Binary file paths
- Boolean or trinary values
- Date values
- Date/time values
- Date-like fields
- Strings
- Tokenised field values
- URIs
- URLs
- Work types

### Keys should NOT always be set

For any dictionary/hash object, e.g. a contributor, a funder, an ORA object, previous advice was that all the keys for that object shall be present in all output. However, this rule was being completely ignored in XML and makes exported JSON longer and less useful than the shortened version
- If no value is present for that key, then the rules 'Where a scalar value is not set' or 'Where a list is empty' shall be followed.

EXAMPLE OF BAD PRACTICE (JSON)

```
    "abstract": "This is an abstract",
    "alternative_title": "",  # Bad because this should be none
    "keyword": [""], # Bad because this should be an empty array
    "binary_files": [{  # Bad because object is empty
        "file_admin_access_condition_at_deposit": "",
        "file_admin_file_and_record_do_not_match": "",
        "file_admin_fedora3_datastream_identifier": "",
        "file_embargo_comment": "",
        "file_embargo_end_date": "",
        "file_embargo_period": "",
        "file_embargo_reason": "",
        "file_embargo_release_method": "",
        "file_format": "",
        "file_last_access_request_date": "",
        "file_made_available_date": "",
        "file_name": "",
        "file_order": "",
        "file_original_filename": "",
        "file_path": "",
        "file_public_url": "",
        "file_rioxx_file_version": "",
        "file_sha1": "",
        "file_size": "",
        "file_version": ""    
    }],
```

EXAMPLE OF GOOD PRACTICE (Python)

```Python
    "abstract": "This is an abstract",
    "related_items": [{
        "related_item_url": "http://example.com"
    }],
``` 

### Where a scalar value is not set

The handling for an unset value is dependent on the environment.

- In code, it can be expressed as the value of the language primitive for null values: e.g. `None` (python), `Nil` (Ruby), `null` (Javascript)
- In XML serialisation it should not be expressed at all - i.e. in XML the value will not be present, rather than <mods:identifier type="isbn10"/>
- In Solr, the key should not be set
- In JSON serialisation, the key should not be set

### Where a list is empty

- In code, it should be expressed as the value of the empty list/array object: '[]'
- In XML serialisation it should not be expressed at all - i.e. in XML the value will not be present, rather than <ora_admin:history/>
- In Solr, the key should not be set
- In JSON serialisation, the key should not be set

### Binary file paths

The property binary_files__file_path, if used, should point to a binary file location which allows retrieval of that binary file. Where metadata is being sent to an external service, it should be a file location usable by that external service. Where serialized for preservation terms, it should contain the location of the server on which the file is stored. If stored within an OCFL location, this will not be possible, as the conventional file path may not be known or predicable (cf. https://ocfl.io/0.9/spec/#example-object-diff-paths). However, within any specific OCFL-aware content system, the binary file will be retrievable from its identifier + the identifier of its parent object; as a result this value SHOULD be set to a the OCFL logical file path relative to the object. In current ORA DPS practice, this would be the fileset id of the binary file.

### Boolean or trinary values

- If a data format is boolean OR trinary, then a string shall be used with the value "yes", "no" or the equivalent for an unset value in that environment
- The data model spreadsheet shall indicate that a field is boolean/trinary
- The data model spreadsheet shall indicate the default value

### Date values
- Dates shall be stored and serialized as ISO strings, in the format YYYY-MM-DD
- `rights_copyright_date` is not a date field, and should be processed as a 'Date-like field'
- The data model spreadsheet shall indicate that a field is a date value, the level of required precision (e.g. year, day) and any default values
- Specific implementations, e.g. Solr, may choose to add additional precision where this is necessary for storage
- If precision needs to be added to a date field, the earliest legitimate value will be used e.g 1978-01-01 for day level precision for the year 1978

### Date/time values ("datestamps")
- Datestamps shall be stored and serialized as ISO formated UTF8 strings, "YYYY-MM-DDTHH:MM:SSZ"
- The data model spreadsheet shall indicate when a field is a date/time, the level of required precision (e.g hour, minute), and any default values
- Specific implementations, e.g. Solr, may choose to add additional precision where this is necessary for storage
- Datestamps shall be timezoned to GMT, values shall be converted where necessary to their GMT equivalents
- If precision needs to be added to date/time field, the earliest legitimate value will be used e.g 1978-05-05T00:00:00Z for time level precision for the day May 5, 1978

### Date-like fields 
- Fields containing date-like information that are not ISO dates shall be stored and serialized as strings for later processing (e.g `data_coverage_temporal_start_date`)
- The data model spreadsheet shall indicate that a field is a date field that is stored as a free text string
- `rights_copyright_date` is a date-like field and should be stored as a four digit string

### Strings
- String values shall be stored and serialized in UTF8
- String format is the default value in the data model spreadsheet, and does not need to be specified

### Tokenised string values
A tokenised string value is a string that comes from a limited list of legitimate values, e.g "English", "Open access", "38b"

- The string values stored and serialized for a field will be specified in the data model spreadsheet or linked to from it.
-- This value can be converted for solrization or intermediate format purposes!
- The spreadsheet shall indicate where a value is a tokenised value, and the location of the list of valid values and their display equivalents where relevant
-- In linked YML files, the `id` shall be the value, the `term` is what is displayed to the user at a given time
- These tokenised values will become part of the datamodel
- Where possible, tokenised values shall be separated by semicolons

Specific rules
- `history__automatically_updated_fields` shall contain an alphabetically ordered semi-colon separated list of updated values in their extended format, as specified above, with no padded whilespace, e.g. `subject;record_publication_date;keyword`
- `language` shall be stored and serialized as a string, which equate to the language name value in ISO 639-2 or 639-3, e.g. "English", "French, Old (842–ca. 1400)"
- `subjects` shall be FAST subject headings stored and serialized as a string
-- Validation of FAST subjects is a post migration task
- Affiliation values (`contributors__department`, `contributors__division`, `contributors__research_group`, `contributors__sub_department`, `contributors__sub_unit`, `contributors__oxford_college`) shall be derived from BizTalk
-- Affiliation values shall use the BizTalk UPPER CASE format, e.g. "CONTINUING EDUCATION"
-- College affiliations (`contributors__oxford_college`) shall use the BizTalk short form, e.g. "QUEENS" not "THE QUEEN'S COLLEGE"
- `record_first_reviewed_time` and `record_subsequent_review_time` are tokenised values from the "review_times" authority - a decimal number of hours spent reviewing, stored as a string, e.g. "0.5" (30 minutes); not a timestamp

### URIs
- URIs shall be stored and serialized as strings
- URIs shall be valid URIs
- The data model spreadsheet shall indicate where a value is a URI and not a URL

### URLs
- URLs shall be stored and serialized as strings
- URLs must be valid URLs and include protocol
- No trailing slashes
- The data model spreadsheet shall indicate when a value is a URL
- URLS shall use https over http, and web addressable formats over others

### Work types
- Work types shall be passed as strings in the data model format, e.g. "Journal article"
- A mapping between data model work types and Hyrax class names is provided below:

```Ruby
data_model_to_hyrax_class_mappings = {
    "Book" => "Book",
    "Book section" => "BookSection",
    "Composition" => "Composition",
    "Conference item" => "ConferenceItem",
    "Dataset" => "Dataset",
    "Ephemera" => "Ephemera",
    "Internet publication" => "InternetPublication",
    "Journal article" => "JournalArticle",
    "Patent" => "Patent",
    "Preprint" => "Preprint",
    "Physical object" => "PhysicalObject",
    "Record" => "Record",   
    "Report" => "Report",
    "Thesis" => "Thesis",
    "Universal test object" => "UniversalTestObject",
    "Working paper" => "WorkingPaper"
}

```

