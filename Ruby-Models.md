# Ruby Models
This is a draft of the proposed ruby models for Triumph.  For descriptions of each field, and an overall entity model list, see the [Entity Model](https://github.com/armstrhb/Triumph/wiki/Entity-Model) page.

## Achievement
* string :title
* belongs_to :realm
* belongs_to :category
* belongs_to :rarity
* integer :points
* timestamps
* date :active_start
* date :active_end
* boolean :repeatable
* integer :required_ticks
* string :description

## Rarity
* string :name
* has_many :achievements
* belongs_to :realm

## Category
* string :name
* has_many :achievements
* belongs_to :realm

## Realm
* string :name
* boolean :active
* belongs_to :admin_group
* timestamps
* has_many :achievements
* has_and_belongs_to_many :users 

## Achievement Progress
* belongs_to :achievement
* belongs_to :user
* has_one :realm, through :achievement
* timestamps
* integer :ticks
* boolean :completed
* datetime :complete_date

## User
* string :username
* timestamps
* boolean :active
* has_many :achievement_progresses
* has_and_belongs_to_many :groups
* has_and_belongs_to_many :realms

## Group
* string :name
* has_and_belongs_to_many :users  
