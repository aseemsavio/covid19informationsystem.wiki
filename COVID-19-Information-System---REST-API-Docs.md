COVID-19 Information System was born out of the need to keep people informed about the spread of the unfortunate pandemic that's been haunting the world. This API gets updated information from a reliable source - **CSSE at Johns Hopkins University**.  The service will remain free of any charge for as long as the consumer doesn't use this service for any monetary benefits. Since the microservice is hosted on a free Heroku dyno, please bear with any latency that you might experience while interacting with it.

### List of Routes
**GET**     `/api/v1/timeSeries`

_Must contain your **authorization-code** in the request header._

Get Time Series data of the confirmed and death cases.

Example Response:
`{
    "status": "OK",
    "totalResults": 248,
    "timeSeriesData": [
        {
            "id": "5e7f0b9979bdba0477c6fb04",
            "province": "",
            "country": "Afghanistan",
            "latitude": 33,
            "longitude": 65,
            "confirmedCount": [
                0,
                0
            ],
            "deathCount": [
                0,
                0
            ]
        }, ] }`



