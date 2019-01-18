## Frontend Routes

### ### ### + `Root`
### ### ###   + `App`

### ### ###     + `NavBar`
### ### ###      `_-render main component with routes below-_`
### ### ###     + `Footer`

------------------------------

+ `/`
  + `SignUp` if signed out
  + `FindMeetSup` if signed in


+ `/login`
  + `SessionForm`


+ `/create`
  + `NewMeetSup`


+ `/groups/:groupId`
  + `GroupShow`

     * `EventIndex`
        * `EventIndexItem`

     * `MembersShow`
        * `MembersShowMember`


+ `/groups/:interestsId`
  + `GroupInterestShow`


+ `/groups/:city`
  + `GroupCityShow`