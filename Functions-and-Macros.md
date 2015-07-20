Standard function declaration:
```javascript
hello := func(who)
{
   print ('hello ' + who)
}
```

Or written as a lambda expression:
```javascript
hello := who => print ('hello ' + who)
```

Switch/Case macro:
```javascript
switch :=  func(exp, body.ref)
{
    matched = false;
    case := func (value, caseBody.ref)
    {   
        if (exp == value)
        {
            caseBody();
            matched = true;
        }
    }
    default := func (defaultBody.ref)
    {
        if (matched == false)
        {
            defaultBody();
        }
    }
    body();
}
```