# PaginatedCalendarEventList

An offset-based list of CalendarEvents

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_next** | **bool** | Whether there are more results after this page. | [optional] 
**next_cursor** | **str** | The cursor for the next page. | [optional] 
**results** | [**list[CalendarEvent]**](CalendarEvent.md) |  | [optional] 
**total_count** | **int** | The total number of results that the query would return if there were no pagination. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


