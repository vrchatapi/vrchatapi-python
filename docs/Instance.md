# Instance

* `hidden` field is only present if InstanceType is `hidden` aka \"Friends+\", and is instance creator. * `friends` field is only present if InstanceType is `friends` aka \"Friends\", and is instance creator. * `private` field is only present if InstanceType is `private` aka \"Invite\" or \"Invite+\", and is instance creator.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_type** | **str** | &#x60;type&#x60;, &#x60;groupAccessType&#x60; and &#x60;canRequestInvite&#x60; folded into one value.  | &#x60;type&#x60; | &#x60;groupAccessType&#x60; | &#x60;canRequestInvite&#x60; | &#x60;accessType&#x60; | | --- | --- | --- | --- | | &#x60;public&#x60; | | | &#x60;public&#x60; | | &#x60;friends&#x60; | | | &#x60;friends&#x60; | | &#x60;hidden&#x60; | | | &#x60;friendsPlus&#x60; | | &#x60;private&#x60; | | &#x60;false&#x60; | &#x60;invite&#x60; | | &#x60;private&#x60; | | &#x60;true&#x60; | &#x60;invitePlus&#x60; | | &#x60;group&#x60; | &#x60;public&#x60; | | &#x60;groupPublic&#x60; | | &#x60;group&#x60; | &#x60;plus&#x60; | | &#x60;groupPlus&#x60; | | &#x60;group&#x60; | &#x60;members&#x60; | | &#x60;group&#x60; | | 
**active** | **bool** |  | [optional] [default to True]
**age_gate** | **bool** |  | [optional] 
**calendar_entry_id** | **str** |  | [optional] 
**can_request_invite** | **bool** |  | [optional] [default to True]
**capacity** | **int** |  | [optional] 
**category_id** | **str** |  | [optional] 
**client_number** | **str** | Always returns \&quot;unknown\&quot;. | 
**closed_at** | **datetime** |  | [optional] 
**content_settings** | [**InstanceContentSettings**](InstanceContentSettings.md) |  | [optional] 
**creation_languages** | **list[str]** | The &#x60;languages&#x60; the instance was created with. | [optional] 
**creator_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | [optional] 
**description** | **str** |  | [optional] 
**disabled_prop_abilities** | **list[str]** |  | [optional] 
**display_name** | **str** |  | [optional] 
**display_vibe_id** | **str** |  | [optional] 
**dominant_language** | **str** | A BCP-47 language tag. | [optional] 
**friend_icons** | **list[str]** | The &#x60;iconUrl&#x60; of each entry in &#x60;friendOccupants&#x60;, in the same order. | [optional] 
**friend_occupants** | [**list[InstanceFriendOccupant]**](InstanceFriendOccupant.md) |  | [optional] 
**friends** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | [optional] 
**full** | **bool** |  | [default to False]
**game_server_version** | **int** |  | [optional] 
**group_access_type** | [**GroupAccessType**](GroupAccessType.md) |  | [optional] 
**hard_close** | **bool** |  | [optional] 
**has_capacity_for_you** | **bool** |  | [optional] 
**hidden** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | [optional] 
**hype_train** | [**InstanceHypeTrain**](InstanceHypeTrain.md) |  | [optional] 
**id** | **str** | InstanceID can be \&quot;offline\&quot; on User profiles if you are not friends with that user and \&quot;private\&quot; if you are friends and user is in private instance. | 
**instance_id** | **str** | InstanceID can be \&quot;offline\&quot; on User profiles if you are not friends with that user and \&quot;private\&quot; if you are friends and user is in private instance. | 
**instance_persistence_enabled** | **bool** |  | [optional] 
**language_ratio** | **dict(str, object)** |  | [optional] 
**languages** | **list[str]** | The keys of languageRatio, ordered by their share of the instance. | [optional] 
**languages_iso639** | **list[str]** |  | [optional] 
**location** | **str** | Represents a unique location, consisting of a world identifier and an instance identifier, or \&quot;offline\&quot; if the user is not on your friends list. | 
**minimum_avatar_performance** | **str** |  | [optional] 
**n_users** | **int** |  | 
**name** | **str** |  | 
**nonce** | **str** |  | [optional] 
**owner_id** | **str** | A groupId if the instance type is \&quot;group\&quot;, null if instance type is public, or a userId otherwise | [optional] 
**permanent** | **bool** |  | [default to False]
**photon_region** | [**Region**](Region.md) |  | 
**platforms** | [**InstancePlatforms**](InstancePlatforms.md) |  | 
**player_persistence_enabled** | **bool** |  | [optional] 
**private** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | [optional] 
**queue_enabled** | **bool** |  | 
**queue_size** | **int** |  | 
**recommended_capacity** | **int** |  | 
**region** | [**InstanceRegion**](InstanceRegion.md) |  | 
**role_restricted** | **bool** |  | [optional] 
**secure_name** | **str** |  | 
**short_name** | **str** |  | [optional] 
**strict** | **bool** |  | 
**tags** | **list[str]** | The tags array on Instances usually contain the language tags of the people in the instance.  | 
**type** | [**InstanceType**](InstanceType.md) |  | 
**user_count** | **int** |  | 
**user_icons** | **list[str]** |  | [optional] 
**users** | [**list[LimitedUserInstance]**](LimitedUserInstance.md) | The users field is present on instances created by the requesting user. | [optional] 
**vibe_ids** | **list[str]** |  | [optional] 
**world** | [**World**](World.md) |  | 
**world_id** | **str** | WorldID be \&quot;offline\&quot; on User profiles if you are not friends with that user. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


