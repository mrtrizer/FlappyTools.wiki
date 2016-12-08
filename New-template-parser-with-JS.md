I think about moving to Node.JS from Python. 
Profs:
- Same language as used in FlappyEngine for scripting
- Brackets are useful for template writing and parsing without spikes.
- Native JSON support. JSON is represented as object instead dictionaries in Python.

Draws:
- Node.js is less native for users (I think). Python is installed by default in many distributives. We used to Python as default script language.

Example of possible project template:
```
{? 
searchFiles(config.src_list, ".*\.h").forEach(function(item) { 
    print(item);
});
?}

{? 
searchFiles(config.src_list, ".*\.cpp").forEach(function(item) { 
    print(item);
});
?}
```