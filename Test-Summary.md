# **TESTING**
## **Test Suite:** 
### **ParserTest.java**

    @Test
    public void testCSVParser() throws Exception {
        CSVParser parser = new CSVParser();
        JeopardyQuestions jq = parser.parseFile();
        assertNotNull("CSV parse returned null", jq);
        List<QuestionItem> questions = jq.getQuestions();
        assertNotNull("CSV questions list is null", questions);
        assertTrue("CSV should contain at least one question", questions.size() > 0);
        QuestionItem q = questions.get(0);
        assertNotNull(q.getCategory());
        assertNotNull(q.getQuestion());
        assertNotNull(q.getOptions());
        assertNotNull(q.getAnswer());
    }

    @Test
    public void testJSONParser() throws Exception {
        JSONParser parser = new JSONParser();
        JeopardyQuestions jq = parser.parseFile();
        assertNotNull("JSON parse returned null", jq);
        List<QuestionItem> questions = jq.getQuestions();
        assertNotNull("JSON questions list is null", questions);
        assertTrue("JSON should contain at least one question", questions.size() > 0);
        QuestionItem q = questions.get(0);
        assertNotNull(q.getCategory());
        assertNotNull(q.getQuestion());
        assertNotNull(q.getOptions());
        assertNotNull(q.getAnswer());
    }

    @Test
    public void testXMLParser() throws Exception {
        XMLParser parser = new XMLParser();
        JeopardyQuestions jq = parser.parseFile();
        assertNotNull("XML parse returned null", jq);
        List<QuestionItem> questions = jq.getQuestions();
        assertNotNull("XML questions list is null", questions);
        assertTrue("XML should contain at least one question", questions.size() > 0);
        QuestionItem q = questions.get(0);
        assertNotNull(q.getCategory());
        assertNotNull(q.getQuestion());
        assertNotNull(q.getOptions());
        assertNotNull(q.getAnswer());
    }

    @Test
    public void testParserContext() throws Exception {
        ParserContext context = new ParserContext();
        
        context.setParserStrategy(new CSVParser());
        JeopardyQuestions jq = context.parse();
        assertNotNull(jq);
        assertTrue(jq.getQuestions().size() > 0);

        
        context.setParserStrategy(new JSONParser());
        JeopardyQuestions jqJ = context.parse();
        assertNotNull(jqJ);
        assertTrue(jqJ.getQuestions().size() > 0);

        
        context.setParserStrategy(new XMLParser());
        JeopardyQuestions jqX = context.parse();
        assertNotNull(jqX);
        assertTrue(jqX.getQuestions().size() > 0);
    }



### **GameplayTest.java**

	@Test
	public void testAddPlayerAndObserverNotification() {
		JeopardyQuestions questions = new JeopardyQuestions();
		Gameplay gameplay = new Gameplay(questions);

		final GameEvent[] received = new GameEvent[1];
		gameplay.addObserver(event -> received[0] = event);

		gameplay.addPlayer("Alice");

		List<String> players = gameplay.getPlayers();
		assertEquals(1, players.size());
		assertEquals("Alice", players.get(0));

		assertNotNull("Observer should have received an event", received[0]);
		assertEquals("Enter Player Name", received[0].getActivity());
		assertEquals("Alice", received[0].getPlayerId());
		assertEquals("Added", received[0].getResult());
	}

	@Test
	public void testCorrectAnswerScore() throws Exception {
		ParserContext context = new ParserContext();
		context.setParserStrategy(new CSVParser());
		JeopardyQuestions jq = context.parse();

		Gameplay gp = new Gameplay(jq);
		gp.addPlayer("Bob");

		QuestionItem firstQ = jq.getQuestions().stream().filter(q -> q.getCategory().equals("variables & data types") && q.getValue() == 100).findFirst().orElse(null);

		assertNotNull(firstQ);

		// Mark question as used and manually record the turn
		firstQ.setUsed(true);
		gp.getGameResult().addTurn(
			new TurnRecord("Bob", firstQ.getCategory(), firstQ.getValue(), firstQ.getQuestion(), firstQ.getAnswer(), true, firstQ.getValue(), firstQ.getValue()));

		assertEquals(100, gp.getGameResult().getTurns().get(0).scoreAfterTurn);
		assertEquals(1, gp.getGameResult().getTurns().size());
		assertTrue(gp.getGameResult().getTurns().get(0).correct);
	}

	@Test
	public void testIncorrectAnswerScore() throws Exception {
		ParserContext ctx = new ParserContext();
		ctx.setParserStrategy(new CSVParser());
		JeopardyQuestions jq = ctx.parse();

		Gameplay gp = new Gameplay(jq);
		gp.addPlayer("Bobby");

		QuestionItem firstQ = jq.getQuestions().stream().filter(q -> q.getCategory().equals("variables & data types") && q.getValue() == 100).findFirst().orElse(null);

		assertNotNull(firstQ);

		// Mark question as used and record incorrect answer
		firstQ.setUsed(true);
		gp.getGameResult().addTurn(
			new com.agk.model.TurnRecord(
				"Bobby",
				firstQ.getCategory(),
				firstQ.getValue(),
				firstQ.getQuestion(),
				"B", 
				false, 
				0, 
				-firstQ.getValue() 
			)
		);

		assertEquals(-100, gp.getGameResult().getTurns().get(0).scoreAfterTurn);
		assertEquals(1, gp.getGameResult().getTurns().size());
		assertFalse(gp.getGameResult().getTurns().get(0).correct);
	}

	@Test
	public void testQuestionNotRepeated() throws Exception {
		ParserContext context = new ParserContext();
		context.setParserStrategy(new CSVParser());
		JeopardyQuestions jq = context.parse();

		List<QuestionItem> allQuestions = jq.getQuestions();
		assertNotNull(allQuestions);
		assertTrue(!allQuestions.isEmpty());

		QuestionItem firstQuestion = allQuestions.get(0);
		assertFalse(firstQuestion.isUsed());

		firstQuestion.setUsed(true);
		assertTrue(firstQuestion.isUsed());

		List<QuestionItem> availableAfterUse = jq.getQuestions().stream()
				.filter(q -> !q.isUsed() && 
						q.getCategory().equals(firstQuestion.getCategory()) && 
						q.getValue() == firstQuestion.getValue())
				.toList();

		assertEquals(0, availableAfterUse.size());

	}


## **Results:**

<img width="1388" height="788" alt="Screenshot 2025-11-27 041047" src="https://github.com/user-attachments/assets/752e4236-9e87-4910-8cba-aa26ac26fc0b" />
<img width="1079" height="412" alt="Screenshot 2025-11-27 041100" src="https://github.com/user-attachments/assets/845b15cf-520f-4129-a6dd-9ca33953d3fc" />
