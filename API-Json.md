# Action

Documents all of the activities in Trello.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Action

## Constructors

### Action(string id, TrelloAuthorization auth)

Creates a new [Action](API-Actions#action) instance.

**Parameter:** id

The action&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, Manatee.Trello.TrelloAuthorization.Default will be used.

## Events

### Action&lt;Action, IEnumerable&lt;string&gt;&gt; Updated

Raised when any data on the [Action](API-Actions#action) instance is updated.

## Methods

### void Delete()

Permanently deletes the action from Trello.

#### Remarks

This instance will remain in memory and all properties will remain accessible.

### string ToString()

Returns a string that represents the action. The content will vary based on the value of Manatee.Trello.Action.Type.

**Returns:** A string that represents the action.

# ActionData

Exposes any data associated with an action.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ActionData

# ActionType

Enumerates known types of [Action](API-Actions#action)s.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ValueType
- ActionType

## Fields

### static [ActionType](API-Actions#actiontype) AddAttachmentToCard

Indicates an [Attachment](API-Attachments#attachment) was added to a [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) AddChecklistToCard

Indicates a [CheckList](API-Cards#checklist) was added to a [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) AddMemberToBoard

Indicates a [Member](API-Members#member) was added to a [Board](API-Boards#board).

### static [ActionType](API-Actions#actiontype) AddMemberToCard

Indicates a [Member](API-Members#member) was added to a [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) AddMemberToOrganization

Indicates a [Member](API-Members#member) was added to an [Organization](API-Organizations#organization).

### static [ActionType](API-Actions#actiontype) AddToOrganizationBoard

Indicates a [Organization](API-Organizations#organization) was added to a [Board](API-Boards#board).

### static [ActionType](API-Actions#actiontype) CommentCard

Indicates a comment was added to a [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) ConvertToCardFromCheckItem

Indicates a [CheckItem](API-Cards#checkitem) item was converted to [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) CopyBoard

Indicates a [Board](API-Boards#board) was copied.

### static [ActionType](API-Actions#actiontype) CopyCard

Indicates a [Card](API-Cards#card) was copied.

### static [ActionType](API-Actions#actiontype) CopyCommentCard

Indicates a comment was copied from one [Card](API-Cards#card) to another.

### static [ActionType](API-Actions#actiontype) CreateBoard

Indicates a [Board](API-Boards#board) was created.

### static [ActionType](API-Actions#actiontype) CreateCard

Indicates a [Card](API-Cards#card) was created.

### static [ActionType](API-Actions#actiontype) CreateList

Indicates a [List](API-Lists#list) was created.

### static [ActionType](API-Actions#actiontype) CreateOrganization

Indicates an [Organization](API-Organizations#organization) was created.

### static [ActionType](API-Actions#actiontype) DeleteAttachmentFromCard

Indicates an [Attachment](API-Attachments#attachment) was deleted from a [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) DeleteBoardInvitation

Indicates an invitation to a [Board](API-Boards#board) was rescinded.

### static [ActionType](API-Actions#actiontype) DeleteCard

Indicates a [Card](API-Cards#card) was deleted.

### static [ActionType](API-Actions#actiontype) DeleteOrganizationInvitation

Indicates an invitation to an [Organization](API-Organizations#organization) was rescinded.

### static [ActionType](API-Actions#actiontype) DisablePlugin

Indicates a plugin was disabled.

### static [ActionType](API-Actions#actiontype) DisablePowerUp

Indicates a power-up was disabled.

### static [ActionType](API-Actions#actiontype) EmailCard

Indicates a [Card](API-Cards#card) was created via email.

### static [ActionType](API-Actions#actiontype) EnablePlugin

Indicates a plugin was enabled.

### static [ActionType](API-Actions#actiontype) EnablePowerUp

Indicates a power-up was enabled.

### static [ActionType](API-Actions#actiontype) MakeAdminOfBoard

Indicates a [Member](API-Members#member) was made an admin of a [Board](API-Boards#board).

### static [ActionType](API-Actions#actiontype) MakeNormalMemberOfBoard

Indicates a [Member](API-Members#member) was made a normal [Member](API-Members#member) of a [Board](API-Boards#board).

### static [ActionType](API-Actions#actiontype) MakeNormalMemberOfOrganization

Indicates a [Member](API-Members#member) was made a normal [Member](API-Members#member) of an [Organization](API-Organizations#organization).

### static [ActionType](API-Actions#actiontype) MakeObserverOfBoard

Indicates a [Member](API-Members#member) was made an observer of a [Board](API-Boards#board).

### static [ActionType](API-Actions#actiontype) MemberJoinedTrello

Indicates a [Member](API-Members#member) joined Trello.

### static [ActionType](API-Actions#actiontype) MoveCardFromBoard

Indicates a [Card](API-Cards#card) was moved from one [Board](API-Boards#board) to another.

### static [ActionType](API-Actions#actiontype) MoveCardToBoard

Indicates a [Card](API-Cards#card) was moved from one [Board](API-Boards#board) to another.

### static [ActionType](API-Actions#actiontype) MoveListFromBoard

Indicates a [List](API-Lists#list) was moved from one [Board](API-Boards#board) to another.

### static [ActionType](API-Actions#actiontype) MoveListToBoard

Indicates a [List](API-Lists#list) was moved from one [Board](API-Boards#board) to another.

### static [ActionType](API-Actions#actiontype) RemoveChecklistFromCard

Indicates a [CheckList](API-Cards#checklist) was removed from a [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) RemoveFromOrganizationBoard

Indicates an [Organization](API-Organizations#organization) was removed from a [Board](API-Boards#board).

### static [ActionType](API-Actions#actiontype) RemoveMemberFromCard

Indicates a [Member](API-Members#member) was removed from a [Card](API-Cards#card).

### static [ActionType](API-Actions#actiontype) UnconfirmedBoardInvitation

Indicates an invitation to a [Board](API-Boards#board) was created.

### static [ActionType](API-Actions#actiontype) UnconfirmedOrganizationInvitation

Indicates an invitation to an [Organization](API-Organizations#organization) was created.

### static [ActionType](API-Actions#actiontype) Unknown

Not recognized. May have been created since the current version of this API.

#### Remarks

This value is not supported by Trello&#39;s API.

### static [ActionType](API-Actions#actiontype) UpdateBoard

Indicates a [Board](API-Boards#board) was updated.

### static [ActionType](API-Actions#actiontype) UpdateCard

Indicates a [Card](API-Cards#card) was updated.

### static [ActionType](API-Actions#actiontype) UpdateCheckItemStateOnCard

Indicates a [CheckItem](API-Cards#checkitem) was checked or unchecked.

### static [ActionType](API-Actions#actiontype) UpdateChecklist

Indicates a [CheckList](API-Cards#checklist) was updated.

### static [ActionType](API-Actions#actiontype) UpdateList

Indicates a[List](API-Lists#list) was updated.

### static [ActionType](API-Actions#actiontype) UpdateMember

Indicates a [Member](API-Members#member) was updated.

### static [ActionType](API-Actions#actiontype) UpdateOrganization

Indicates an [Organization](API-Organizations#organization) was updated.

# ReadOnlyActionCollection

A read-only collection of actions.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Action&gt;
- ReadOnlyActionCollection

# CommentCollection

A collection of [Action](API-Actions#action)s of types [ActionType.CommentCard](API-Actions#static-actiontype-commentcard) and [ActionType.CopyCommentCard](API-Actions#static-actiontype-copycommentcard).

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Action&gt;
- ReadOnlyActionCollection
- CommentCollection

## Methods

### [Action](API-Actions#action) Add(string text)

Posts a new comment to a card.

**Parameter:** text

The content of the comment.

**Returns:** The [Action](API-Actions#action) associated with the comment.

