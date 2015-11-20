The `ApiResponseV2` response type is the standard response payload for most APIs.

    /// <summary>
    /// Wraps the response based on our documented API.
    /// </summary>
    /// <typeparam name="T"></typeparam>
    public class ApiResponseV2<T>
    {
        /// <summary>
        /// The payload being returned to the requestor.
        /// </summary>
        public IEnumerable<T> Data { get; set; }

        /// <summary>
        /// Used in paginated requests to indicate the number of records available. This feature is not enabled for all calls,
        /// so please contact developer support for more information.
        /// </summary>
        public int? Total { get; set; }

        /// <summary>
        /// Allows shorthand construction of the wrapper.
        /// </summary>
        /// <param name="data"></param>
        public ApiResponseV2(T data)
        {
            Data = new[] { data };
            Total = 1;
        }

        /// <summary>
        /// Allows shorthand for IEnumerable types
        /// </summary>
        /// <param name="data"></param>
        public ApiResponseV2(IEnumerable<T> data)
        {
            Data = data;
            Total = data.Count();
        }
    }

### JSON payload

    {
      "data": [ // Example resource
        {
          "$id": "2",
          "patientId": 1,
          "userId": 1,
          "profileImagePath": "sample string 2",
          "fullName": "sample string 3",
          "phone": "sample string 4",
          "isAuthorized": true,
          "isActive": true
        },
        {
          "$ref": "2"
        }
      ],
      "total": 1
    }

The content of the **data** field is always a collection, even if there is only one response returned. This makes it easier for API consumers to parse the response without have multiple code paths. The API consumer can determine the count of the response by examining the length of this array. The "total" value facilitates oData-type usage, and is good for pagination.