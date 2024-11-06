```
import requests
api_url = "https://advert-api.wildberries.ru/adv/v1/promotion/adverts?type=8&order=change&direction=asc"
api_key = "joxNTExNTY2MTB9.h4A6DP8kxL6UJo3WR92TvjIQjQW-Pm1wj4JaA8Nxb6PvhzhrMMx22bBGVDFOzQQRXeTqd"
headers = {
    "Authorization": api_key,
    "Content-Type": "application/json"
}
response = requests.post(api_url, headers=headers, json=[])
data = response.json()
for item in data:
    adv_create_time = item.get('createTime')
    adv_auto_params = item.get('autoParams', {})
    adv_auto_params_cpm = adv_auto_params.get('cpm')
    adv_auto_params_subject = adv_auto_params.get('subject', {})
    adv_auto_params_subject_name = adv_auto_params_subject.get('name')
    adv_auto_params_subject_id = adv_auto_params_subject.get('id')
    adv_auto_params_nms = ", ".join(map(str, adv_auto_params.get('nms', [])))
    adv_name = item.get('name')
    adv_advert_id = item.get('advertId')
    adv_status = item.get('status')
    adv_type = item.get('type')
```