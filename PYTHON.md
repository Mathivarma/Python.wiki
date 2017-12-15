'''
Created on 15 Dec. 2017

@author: Mathi
'''

from flask import Flask,jsonify
import json
from flask import request
from flask_restful import Resource, Api
app = Flask(__name__)

def main():

    # create a simple JSON array
    tasks = {'x': 1, 'y': 2, 'z': 3} 
#     data = json.load(tasks)
#     print(data)
    jsonvariable=json.dumps(tasks)
    # change the JSON string into a JSON object
    jsonObject = json.loads(jsonvariable)
    for key,v in jsonObject.items():
        print(key)
        print(v)
    tasks = {"mat":[{'x': 1, 'y': 2, 'z': 3}]}
    jsonvariable=json.dumps(tasks)
    # change the JSON string into a JSON object
    jsonObject = json.loads(jsonvariable)
    for item in jsonObject["mat"]:
        for key,v in item.items():
            print(key)
            print(v)
    
    data = {"John":[{"age":36,"dateOfBirth":"1980/06/20","address":{"addressLine1":"Out in the sticks","addressLine2":"Somewhere"}}]}
    # print the keys and values
    for item in data["John"]:
        print (item["age"]) 
    data = {"John":{"age":36,"dateOfBirth":"1980/06/20","address":{"addressLine1":"Out in the sticks","addressLine2":"Somewhere"}},"Mathi":{"age":36,"dateOfBirth":"1980/06/20","address":{"addressLine1":"Out in the sticks","addressLine2":"Somewhere"}}}  
    for key,v in data.items():
       # value = jsonObject[key]
        print(key)
        print (v['address'])
        print (v['address']['addressLine1'])
        print (v['address']['addressLine2'])
        
        print(v['age'])
        # print("The key and value are ({}) = ({})".format(key, value))

    pass

@app.route('/')
def hello():
    return "Hello World!"

@app.route('/post')
def hello1():
    return "Hello World!"

if __name__ == '__main__':
    main()
    app.run()

