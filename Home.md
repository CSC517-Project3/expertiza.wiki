Welcome to the expertiza wiki!


'index', 'create_edit' case when current_user_has_student_privileges? returns true already done 

We added 'when action destroy is accessed' returns nil because access is only checked for 'index' and 'create' according to AnswerTagsController lines 7-12



'index', 'create_edit' case when current_user_has_student_privileges? returns nil already done  
We added 'when action destroy is accessed' returns nil because access is only checked for 'index' and 'create' according to answer tag controller


'when there is one answer tag for given user_id, assignment_id, questionnaire_id'

'when there are no answer tag for given random user_id, assignment_id, questionnaire_id'

"when assignment_id and questionnaire_id are not provided"

We checked for when there is no answer tag for given ids - student, assignment, questionnaire, and all --> created student2 for this scenario


