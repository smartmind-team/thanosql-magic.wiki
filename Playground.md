# Playground 

## Developer's Playground

ThanoSQL Developer들이 개발을 하다가 만들었지만 당장 사용하지 않는 code들을 모아두는 장소입니다. 

1. `parse.py` 에서 ';'으로 멀티쿼리 파싱해주는 function
```python
def split_string_to_query_list(s: str) -> list:
    """
    Split semi-colon containing string to query list and exclude empty string('').
    """
    return list(filter(None, map(lambda x: x.strip(), s.split(";"))))
```

1. `parse.py` 에서 SQL문에 들어가 있는 파이썬 변수를 변환해주는 function
```python
def convert_local_ns(query_string, local_ns) -> str:
    # remove local_ns items with ModuleType
    local_ns = {
        key: val for key, val in local_ns.items() if not isinstance(val, ModuleType)
    }

    # variables need to be converted
    var_list = list(set(map(str.strip, re.findall(r"=( *?\w+)", query_string))))

    # modifying query_string
    for i in range(len(var_list)):
        var = local_ns.get(var_list[i])
        if var:
            query_string = query_string.replace(var_list[i], f"'{str(var)}'")

    return query_string
```