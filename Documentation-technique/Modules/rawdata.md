```
SurveyRawData
    dataMode = "<nom du mode>"
    questionnaires
        QuestionnaireData
            identifier = "<identifiant UE>"
            answers
                GroupInstance
                    groupName = Constants.ROOT_GROUP_NAME
                    groupId = null
                    values
                        "<nom de variable>": "<valeur>"
                        ...
                    subGroups
                        "<nom de groupe>": GroupData
                            groupName = "<nom de groupe>"
                            groupInstances
                                "<id d'instance>": GroupInstance
                                    groupName = "<nom du groupe>"
                                    groupId = "<id de l'instance>"
                                    values
                                        ...
                                    subGroups
                                        ...
                                "<id d'instance>": GroupInstance
                                    ...
                        ...
        ...

```
