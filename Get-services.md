# `GET /services`
Get services with filter

## Required Header

## URL Params
### Required
* filterText: the string in the search box.(if the filterText is "", it cover all the result.
### Optional
* serviceType: string in filter of the Service Type (to search). 
* locationName: string in filter of the location of the service (to search).
* status: `pending|active|inactive`
*(pending: Dịch vụ chưa được admin duyệt.
active:Dịch vụ đã được duyệt và có thể hiển thị lên trang tìm kiếm.
inactive: Dịch vụ bị admin từ chối.)

## Data Params

## Success Response

## Error Response