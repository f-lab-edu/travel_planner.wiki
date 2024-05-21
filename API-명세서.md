- 1. 여행 일정 생성
    
    URL : /plans/create
    
    Method : ‘POST’
    
    ```python
    Request Body
    
    {
    	"name" : "string",
    	"start_date": "YYYY-MM-DD",
    	"end_date": "YYYY-MM-DD"
    }
    ```
    
    ```python
    Response
    {
    	"id": "integer",
    	"name": "string",
    	"start_date": "YYYY-MM-DD",
    	"end_date": "YYYY-MM-DD",
    	
    }
    ```
    
- 2. 여행 일정 조회
    
    URL : /plans/{plans_id}/days/{date}
    
    Method : ’GET’
    
    ```python
    Response
    {
        "id": "integer",
        "name": "string",
        "date": "2024-05-08",
        "locations": [
              {
                "id": "integer",
                "name": "string",
                "latitude": "float",
                "longitude": "float"
              }
          ]
    }
    
    ```
    
- 3. 장소 추가
    
    URL: /plans/{plans_id}/days/{date}/locations
    
    Method : ‘POST’
    
    ```python
    Request body
    {
    	"name" : "string",
    	"latitude": "float",
    	"longitude": "float"
    }
    ```
    
    ```python
    Response
    
    {
    	"id": "integer",
    	"name": "string",
    	"latitude": "float",
    	"longitude": "float"
    
    }
    ```
    
- 4. 장소 삭제
    
    URL: /plans/{plans_id}/days/{date}/locations/{location_id}
    
    Method : ‘DELETE’

    ```python

    Response
    {
        "message": "Location deleted successfully",
        "location_id": 123
    }
    ```

    - error 발생시
    ```python

     Response
     {
        "error": "Location not found"
     }
    ```

    
- 5. 교통 수단 조회