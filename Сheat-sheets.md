Password complexity checker
x - String

`def checkio(x) -> bool:
    if re.search('((?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{10})', x):
        return True
    else:
        return False
`