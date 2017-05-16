### DataType

```JS
{
    "name": "...",
    "parameters": [{}, {}]  // parameters for generic type, DataType list
}
```

### Operation

```JS
{
    "id": 0,
    "name": "...",
    "input": [],  // DataType list
    "output": []  // DataType list
}    
```

### MnemonicsValue

```JS
{
    "value": "...",  // Storage id's for stored values, exact values for transient ones
    "type": {}       // DataType
}
```

### ComputationGraph

```JS
{
    "operations": [],          // Operation list
    "dependencies": [[], []],  // list of int lists; dependencies[i] is list of dependencies (empty if none) 
                               // for operation with id=i
    "mnemonicsTable": {
        "A": {}                // mnemonics name and MnemonicsValue as value
    }
}
```