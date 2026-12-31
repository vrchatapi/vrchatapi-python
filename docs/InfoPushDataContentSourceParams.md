# InfoPushDataContentSourceParams


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**featured_results** | [**CalendarEventDiscoveryInclusion**](CalendarEventDiscoveryInclusion.md) |  | [optional] 
**minimum_interest_count** | **int** |  | [optional] 
**require_linked_instance** | **bool** |  | [optional] 
**scope** | [**CalendarEventDiscoveryScope**](CalendarEventDiscoveryScope.md) |  | [optional] 
**upcoming_offset_minutes** | **int** |  | [optional] 
**upcoming_sort** | [**CalendarEventDiscoverySort**](CalendarEventDiscoverySort.md) |  | [optional] 
**any_world_tag** | **list[str]** |  | [optional] 
**boost** | [**list[InstanceDiscoveryBoost]**](InstanceDiscoveryBoost.md) |  | [optional] 
**capacity_limit** | [**InstanceDiscoveryCapacityLimit**](InstanceDiscoveryCapacityLimit.md) |  | [optional] 
**group_hosted** | **bool** |  | [optional] 
**group_id** | **list[str]** |  | [optional] 
**max_occupants** | **int** |  | [optional] 
**min_occupants** | **int** |  | [optional] 
**min_spots_left** | **int** |  | [optional] 
**min_spread** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | [optional] 
**mode** | [**InstanceDiscoveryMode**](InstanceDiscoveryMode.md) |  | [optional] 
**n** | **int** |  | [optional] 
**not_world_tag** | **list[str]** |  | [optional] 
**world_id** | **list[str]** |  | [optional] 
**world_pool** | [**InstanceDiscoveryWorldPool**](InstanceDiscoveryWorldPool.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


