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
#SSL 옵션 disable처리
          
payload = {'dataHeader':{},'dataBody':{'업체코드':'101','페이지번호':'1'}}
#post 데이터 BODY dict 타입

payload2=json.dumps(payload, ensure_ascii=False).encode()
#dict -> json str -> byte

apikey = '발급받은APIKEY'

url = 'https://dev-openapi.kbstar.com:8443/land/openapi/price/v1/page'


hskey = base64.b64encode(hmac.new(apikey.encode(), payload2, digestmod=hashlib.sha256).digest()).decode()
#hmac-sha256 base64 인코딩 -> str
#byte 타입으로 key와 msg 입력

headers = {
    'apikey': apikey,
    'hskey': hskey,
    'Content-type': 'application/json',
    'charset' : 'UTF-8'
}
# 헤더부 선언

req = Request('POST', url, data=payload2, headers=headers)
# requests 객체 생성
# data 인자는 bytes 타입 수용
# payload2 데이터 body에 한글이 있으므로 byte 타입으로 호출

print(headers)
print(req.data)
print(type(req.data))

prepped = req.prepare()

res = s.send(prepped)
# requests send

pprint.pprint(res.json())