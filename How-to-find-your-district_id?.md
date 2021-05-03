- To subscribe to email notifications for vaccination slots for your district requires the following parameters:
```
{
  "email": "username@gmail.com",
  "district_id": "154"
}
```
- where `district_id` can be retrieved via correlation of two public Co-WIN APIs `/v2/admin/location/states` and `/v2/admin/location/districts/{state_id}`


## Still facing issue find `district_id`? I will make it easy⚡

- Attaching [district.json](https://github.com/davemaharshi7/COVID-19-Vaccine-Availability-Notifier/blob/main/districts.json) file, just find the district name and its attached `district_id` and you are good to go😁

### Reference

[Co-WIN API documentation](https://apisetu.gov.in/public/api/cowin#/)