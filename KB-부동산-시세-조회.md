첫개발 PYTHON 코드

#-*-coding:utf-8
from requests import Request
from requests import Session
import pprint
import hashlib
import hmac
import base64
import json
import requests


s = Session()
s.verify = False
          
payload = {'dataHeader':{},'dataBody':{'업체코드':'101','페이지번호':'1'}}
#post 데이터 BODY
payload2=json.dumps(payload, ensure_ascii=False).encode()

apikey = '발급받은APIKEY'

url = 'https://dev-openapi.kbstar.com:8443/land/openapi/price/v1/page'
#url = 'http://localhost:8888'

hskey = base64.b64encode(hmac.new(apikey.encode(), payload2, digestmod=hashlib.sha256).digest()).decode()

headers = {
    'apikey': apikey,
    'hskey': hskey,
    'Content-type': 'application/json',
    'charset' : 'UTF-8'
}


#req = Request('POST', url, data=json.dumps(payload, ensure_ascii=False).replace(' ', '').encode('utf-8'), headers=headers)

req = Request('POST', url, data=payload2, headers=headers)


print(headers)
print(req.data)
print(type(req.data))

prepped = req.prepare()
res = s.send(prepped)

pprint.pprint(res.json())