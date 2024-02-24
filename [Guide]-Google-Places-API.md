### Google Places API
- 텍스트 검색 (Text Search)
  - [Google Maps Platform Docs](https://developers.google.com/maps/documentation/places/web-service/text-search?hl=ko&_gl=1*ybj8kh*_up*MQ..*_ga*MTQ1NzEyNDk3MS4xNzA4Nzg0ODI0*_ga_NRWSTWS78N*MTcwODc4NDgyNC4xLjAuMTcwODc4NDgyNC4wLjAuMA..&apix_params=%7B%22fields%22%3A%22places.id%2Cplaces.displayName%2Cplaces.formattedAddress%2Cplaces.priceLevel%22%2C%22resource%22%3A%7B%22textQuery%22%3A%22%EA%B0%88%EB%B9%84%22%7D%7D)
  - FieldMask
    - X-Goog-FieldMask: places.id,places.displayName,places.formattedAddress,places.priceLevel,places.location
- 장소 세부 정보 (Place Details)
  - [Google Maps Platform Docs](https://developers.google.com/maps/documentation/places/web-service/place-details?_gl=1*sluai5*_up*MQ..*_ga*MTIyNDU0MTMxNy4xNzA4NzgzMjI0*_ga_NRWSTWS78N*MTcwODc4MzIyNC4xLjAuMTcwODc4MzIyNC4wLjAuMA..&hl=ko&apix_params=%7B%22name%22%3A%22places%2FChIJj61dQgK6j4AR4GeTYWZsKWw%22%2C%22fields%22%3A%22id%2CdisplayName%2Cphotos%2CformattedAddress%2CpriceLevel%2Crating%2CcurrentOpeningHours%22%7D#fieldmask)
  - FieldMask
    - X-Goog-FieldMask: id,displayName,photos,formattedAddress,priceLevel,rating,currentOpeningHours
- 장소 사진 (Place Photo)
  - [Google Maps Platform Docs](https://developers.google.com/maps/documentation/places/web-service/place-photos?_gl=1*7u0rbz*_up*MQ..*_ga*MTIyNDU0MTMxNy4xNzA4NzgzMjI0*_ga_NRWSTWS78N*MTcwODc4MzIyNC4xLjAuMTcwODc4MzMwNS4wLjAuMA..&hl=ko&apix_params=%7B%22name%22%3A%22places%2FChIJj61dQgK6j4AR4GeTYWZsKWw%2Fphotos%2FATplDJam9VJIiP0bkGRdL4tAqoxgn4if43e6HsH6bKOXvAsKbXy-ha_X4eDIsrbEra8oUSjkRZkyVJerGs-J5mf4XiqFyNDN1Cv_GSGW6v-gQfJZl4corj7Osguh9YUmvi5h0-aJlGRktUkgo3jnRxVabnIPNbWoFcxSW91v%2Fmedia%22%2C%22maxHeightPx%22%3A1600%2C%22skipHttpRedirect%22%3Atrue%7D)
  - FieldMask
    - None

### UseCase
- Place Details API 호출을 위해서 Text Search 등에서 FieldMask places.id 를 추가해 얻은 데이터인 id 필드가 필요함
- Place Photo API 호출을 위해서 Place Details, Text Search 등에서 FieldMask places.photos(혹은 photos) 를 추가해 얻은 데이터인 name 필드가 필요함