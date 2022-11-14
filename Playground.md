# Playground 

## Developer's Playground

ThanoSQL Developer들이 개발을 하다가 만들었지만 당장 사용하지 않는 code들을 모아두는 장소입니다. 

1. `Execute.py` 에서 option_param을 받아서 `engine option`과 `registry option`으로 나눠주는 function 
```python

def split_option_param(option_param):
    options = option_param.get(OPTIONS, {})
    options = {item.lower(): value for item, value in options.items()} 

    engine_options_default = {OVERWRITE: False, TABLE_NAME: None, FRAMEWORK: None}
    engine_options = {} 

    for engine_options_default_key, engine_options_default_value in engine_options_default.items(): 
        if engine_options_default_key in options.keys():
            engine_options[engine_options_default_key] = options[engine_options_default_key]
            
            # del does not raise an error even though engine_option is not in options dict.
            del options[engine_options_default_key]
        
        else: 
            engine_options[engine_options_default_key] = options[engine_options_default_value]

    registry_options = options 

    return engine_options, registry_options

```