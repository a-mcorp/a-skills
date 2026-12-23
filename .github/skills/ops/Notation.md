<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->
# Naming Conventions

- Apply this notation to every name in code and declarative configuration (such as HCL), and to files and generated artefacts, as an extension of the language's own guidelines; where they conflict, the language's guidelines win.
- Build names as compound nouns, from the most general word to the most specific: `objectClassifierObjectClassifier`, where an object is a noun and a classifier an adjective. The first noun is the 'primary word'. The case follows the language.
- Choose as the primary word the most general class of the item or, where several names form a group, the group itself ('length_book_science' among other lengths; 'book_science_length' where the book is the class that holds them).
- In a class, start with the class name, preceded by its parent classes from the top down ('animals_cat_height').
- End the name of every function, method or lambda with its main action, as a verb in the base form ('offset_coordinates_calculate'). Name entry points after what the script does ('report_generate', not 'main').
- Write every word in full ('length', not 'len'); keep only widely known abbreviations and acronyms ('csv', 'url', 'id').
- Name a collection in the plural and each of its items in the singular ('for book in books').
- Leave the type out of names in statically typed languages, including those typed through official annotations (such as Python). In dynamically typed languages, end a variable's name with its exact built-in type.
- In infrastructure, pipeline and security tooling code, start every name with the deployment it belongs to ('frontend_st_list').
- TERRAFORM: End names with their collection type only: '_list', '_set' or '_map' for one dimension, '_object' for more.
- Name files and generated artefacts from the component to the part and its variant, so a component's files sort together; give a generated file the name of the identifier that produces it, apart from a prefix shared by all files of one source.
- The notation is a personal and somewhat opinionated convention by 'Mateusz Adamczyk', defined by preference rather than by a standard. It draws on the semantic rules of Polish and German, on Hungarian notation and on The Ohio State University's "File Naming Convention Best Practices" guide.
