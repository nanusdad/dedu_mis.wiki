Welcome to the dedu_mis wiki!

Course.json


/* MMED Course Details */

{
	"course_name":"Master in Medicine Family Medicine",
	"course_short_name":"MMED",
	"duration": {
		"duration_count":2,
		"duration_period": "year",
	},
	
	"extension": {
		"extension_available": true,
		"extension_period": "2 years"
	},
	"admission_start_date":"",
	"admssion_end_date":"",
	"final_selection_date":"",

	"fees": [		
		{ 
			"fees_description":"Course", 			/* course, exam, convocation, post_registration */
			"fees_type":"", 						/*  Full payment, Installment */
			"fees_amount": "",					/* actual rupee amount */
			"fees_last_date":"",
			"fees_currency":"",					/* USD, SAARC and rupees */
			"sponsored": true					
		}
	],
	"academics": {
		"assignments": [
			{
				"assignment_label": "Module 1 - First assignment",
				"assignment_category": "End of Day", 	/* Example: Project, Log Books, End of Day */
				"assignment_submitted": true,
				"assignment_submission_date": "",
				"assignment_grade": "",
				"online_submission": true,
				"post_submission": false,
				"inperson_submission": false
			},
			{
				"assignment_label": "Module 1 - Second assignment",
				"assignment_submitted": true,
				"assignment_submission_date": "",
				"assignment_grade": ""
			}
		],
		"examinations": [
			{
				"exam_type":"",										/* Regular, supplementary, practical, OSCE */
				"exam_description": "Pre-test",
				"exam_eligible": true,						/* Can they attend - algorithm required */
				"exam_attended": true,						
				"exam_grade": ""
			}
		]
	},
	"documentation": [],
	"shipments": [],
	"communications": [],
	"graduation":{},
	"sales":[],
	"requests":[
		{
			"slots": [ 
				{
					"slot_request_sequence_number":"",					/* should it go under contact programs */
					"slot_allocated": true
				}
			]

		}
	]
}