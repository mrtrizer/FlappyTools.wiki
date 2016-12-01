To add modules to your project list them in modules list.

Example:

**./config.json**
```
"modules":[
		"modules/test"
	],
```

**./modules/test/config.json**
```
{
	"name":"test",
    "src": [
        "test.cpp"
    ],
    "include": [
        "."
    ]
}
```