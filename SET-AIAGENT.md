SET AIAGENT [ON|OFF]

<br>Remarks
Use SET AIAGENT ON to allow JAXBase to connect and work with an AI, such as GROK, OPENAI, GEMINI, etc.<br><br>

### Parameters
**ON**<br>
Allows the JAXBase AI commands to work.<br><br>

**OFF**<br>
(default)Turns off all AI controls and disconnects from any active AI API connection.<br><br>

### Note
Any attempt to use an AI class, command, or component while AIAGENT is OFF will raise an error.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[YEAR()]] Function<br>
