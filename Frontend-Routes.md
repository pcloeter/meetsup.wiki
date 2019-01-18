## Frontend Routes

+ `Root`
  + `App`

    + `NavBar`
     --render main component with routes below--
    + `Footer`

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