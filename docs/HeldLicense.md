# HeldLicense

A license with its holder, owner and product.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **datetime** |  | 
**id** | **str** |  | 
**is_active** | **bool** |  | 
**is_current** | **bool** |  | 
**license_holder_display_name** | **str** |  | 
**license_holder_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**license_holder_type** | **str** |  | 
**notes** | **list[object]** |  | 
**owner_display_name** | **str** |  | 
**owner_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**product_id** | **str** |  | 
**product_type** | [**ProductType**](ProductType.md) |  | 
**tags** | **list[str]** |  | 
**until_date** | **datetime** |  | 
**for_action** | [**LicenseAction**](LicenseAction.md) |  | 
**for_id** | **str** | The ID of what the license is for, of the type given by &#x60;forType&#x60;. | 
**for_name** | **str** |  | 
**for_type** | [**LicenseType**](LicenseType.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


