# Entity Models
This page will describe the **entities** within Triumph.  An entity is an object model, such as an achievement.

## Achievement

* **ID** - The unique identifier of this achievement.
* **Title** - The main name of this achievement.
* **Realm** - Foreign Key for the owning realm for this achievement.
* **Category** - Foreign Key for the type of achievement this is.
* **Rarity** - Foreign key for the rarity level of this achievement.
* **Points** - Number of "reputation" points gained when this achievement is obtained.
* **Created** - Date this achievement was created.
* **Updated** - Date this achievement was updated.
* **ActiveStart** - Date this achievement went active.
* **ActiveEnd** - Date this achievement become inactive.
* **Repeatable** - A boolean for whether this achievement can be repeated.
* **RequiredTicks** - A number of ticks that will unlock this achievement (think kill 10 rats).
* **Description** - A short description for the achievement, and what it takes to obtain it.

## Rarity

* **ID** - The unique identifier of this rarity type.
* **Name** - The name of this rarity.

## Achievement Category

* **ID** - The unique identifier of this achievement type.
* **Name** - The name of this category.

## Realm

* **ID** - The unique identifier for this realm.
* **Name** - The name of this realm.
* **Active** - Boolean for whether this realm is active or not.
* **AdminGroupID** - Foreign key for the administrating group.

## Achievement Progress
* **ID** - Unique identifier for this progress.
* **AchievementID** - Foreign key for achievement.
* **UserID** - Foreign key for user.
* **Created** - Date this progress first began.
* **Updated** - Date this progress was last updated.
* **Ticks** - The number of tick of progress made so far.
* **Completed** - Boolean on whether the progress made for this achievement is complete.
* **CompleteDate** - Date this progress was completed.

## User
* **ID** - Unique identifier for the user.
* **Username** - The username for the user. Unique.
* **Created** - The date when this user was created.
* **Active** - Boolean for whether this user is active.

## User Realm Mappings
* **ID** - Unique identifier for this user realm mapping.
* **UserID** - Foreign key for the user.
* **RealmID** - Foreign key for the realm.

## Group
* **AdminGroupID** - Unique identifier for this role.
* **Name** - The name of the group.

## User Group Mappings
* **ID** - Unique identifier for this user group mapping.
* **UserID** - Foreign key for the user.
* **AdminGroupID** - Foreign key for the group.