# ProductPurchase


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buyer_display_name** | **str** |  | 
**buyer_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**first_party** | **bool** |  | [optional] 
**is_buyer** | **bool** |  | 
**is_gift** | **bool** |  | 
**is_receiver** | **bool** |  | 
**is_seller** | **bool** |  | 
**ledger_transaction_id** | **int** |  | [optional] 
**listing_currently_available** | **bool** |  | 
**listing_description** | **str** |  | [optional] 
**listing_display_name** | **str** |  | 
**listing_id** | **str** |  | 
**listing_image_id** | **str** |  | 
**listing_subtitle** | **str** |  | [optional] 
**listing_type** | [**ProductListingType**](ProductListingType.md) |  | 
**products** | [**list[ProductPurchaseProduct]**](ProductPurchaseProduct.md) |  | 
**purchase_active** | **bool** |  | 
**purchase_context** | [**ProductPurchaseContext**](ProductPurchaseContext.md) |  | 
**purchase_current_status** | **str** |  | 
**purchase_date** | **datetime** |  | 
**purchase_duration** | **int** |  | [optional] 
**purchase_duration_type** | **str** |  | [optional] 
**purchase_end_date** | **datetime** |  | 
**purchase_fee** | **int** |  | [optional] 
**purchase_id** | **str** |  | 
**purchase_latest** | **bool** |  | 
**purchase_original_end_date** | **datetime** |  | [optional] 
**purchase_price** | **int** |  | 
**purchase_quantity** | **int** |  | 
**purchase_start_date** | **datetime** |  | 
**purchase_token** | **object** |  | [optional] 
**purchase_type** | **str** |  | 
**purchase_unit_price** | **int** |  | 
**purchase_value** | **int** |  | [optional] 
**receiver_display_name** | **str** |  | 
**receiver_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**recurrable** | **bool** |  | 
**refund_ledger_transaction_id** | **int** |  | [optional] 
**refund_reason** | **str** |  | [optional] 
**refund_reason_type** | **str** |  | [optional] 
**refund_status** | **str** |  | [optional] 
**refund_tokens** | **int** |  | [optional] 
**refund_type** | **str** |  | [optional] 
**refundable** | **bool** |  | 
**refunded** | **bool** |  | [optional] 
**refunded_by** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | [optional] 
**refunded_on** | **datetime** |  | [optional] 
**refunded_stacks** | **list[str]** |  | [optional] 
**seller_display_name** | **str** |  | 
**seller_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**stack_duration** | **int** |  | [optional] 
**stack_duration_type** | **str** |  | [optional] 
**stack_price** | **int** |  | [optional] 
**stack_quantity** | **int** |  | [optional] 
**stack_quantity_consumed** | **int** |  | [optional] 
**stack_quantity_consumed_at_purchase** | **int** |  | [optional] 
**stack_quantity_unconsumed** | **int** |  | [optional] 
**stack_quantity_unconsumed_at_purchase** | **int** |  | [optional] 
**stack_quantity_voided** | **int** |  | [optional] 
**stackable** | **bool** |  | 
**voided** | **bool** |  | [optional] 
**voided_by** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | [optional] 
**voided_completely** | **bool** |  | [optional] 
**voided_on** | **datetime** |  | [optional] 
**voided_stacks** | **list[str]** |  | [optional] 
**will_recur** | **bool** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


