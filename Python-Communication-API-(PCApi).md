# Python Communication API
The PCApi runs on port 9000. It executes a Python script and returns anything that was printed (through stdio) by the script. 

## Usage
For the time being, the request to the API will require 2 query fields: `scriptName` and `args`. The `scriptName` is simply the name of the script that you wish to execute, and `args` is usually an array of data that will be passed to the script as inputs (through stdio).

### Sample interaction
Below is an example on how to use the API.

<b> In Node.Js Server </b>
```javascript
app.get('/', (req, res) => {
   let options = {
      url: 'http://localhost:9000/pyscripts',
      methods: 'GET',
      qs: {
         scriptName: 'somescripts.py',
         args: '[1,2]'
      }
   }

   request(options, (err, response, body) => {
      if (err) throw err;
      else res.send(body);
   });
});
```

<b> In somescripts.py </b>
```python
import sys

def main():
   args = sys.argv
   x = int(args[1])
   y = int(args[2])
   print(x + y)
   print(x - y)

main()
```

<b> Expected response </b>
```
{
   'success': true,
   'body': ['3', '-1']
}
```


### Sample error handling
If in our request we do not give enough arguments, we may come across some error like this.

<b> In Node.Js Server </b>
```javascript
let options = {
   url: 'http://localhost:9000/pyscripts',
   methods: 'GET',
   qs: {
      scriptName: 'somescripts.py',
      args: '[1]' // Note that in somescripts.py, we expect at least 2 arguments
   }
}

request(options, (err, response, body) => {
   if (err) throw err;
   else res.send(body);
});
```
<b> Expected error </b>
```
{
   'success': false,
   'body': {
      "traceback": "Traceback (most recent call last):\r\n  
         File \"routes\\pyscripts\\python-scripts\\somescript.py\", line 11, in <module>\r\n    
         main()\r\n  
         File \"routes\\pyscripts\\python-scripts\\somescript.py\", line 7, in main\r\n    
         y = int(args[2])\r\n
         IndexError: list index out of range\r\n",
      "executable":"py",
      "options":null,"script":"routes\\pyscripts\\python-scripts\\somescript.py",
      "args":[1],
      "exitCode":1
   }
}
```