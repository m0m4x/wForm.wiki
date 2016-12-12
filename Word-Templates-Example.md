### Example 1 - Two Block of Text with Variables

Compile a word template like this:

	[se block1]
	block of text 1

		[se text_type type_1]
		
			text type 1
			[variable1]

			[se text1_option(Print text1 Option?)]
			
				text type 1 option 1
				
			[altrimenti]
			
				text type 1 option 2
				
			[/se]

		[altrimenti type_2]
		
			text type 2
			
		[/se]

	[altrimenti]

	block of text 2
	no other variables

	[/se]

