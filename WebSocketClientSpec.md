

### CONNECT

A Chorus client should send this message first once a web socket connection has been established to the server.
This message must be sent before PUBLISH_STEP

    {
      "type" : "CONNECT"
      "chorusClientId" : "fusionWidgetTestClient"                               # Unique ID representing the client component which must be consistent throughout session
      "description" : "A mock browser client to test Fusion widget library"     # Description of the client component
    }

### PUBLISH_STEP

The Chorus client sends this message to provide details of a Step which the interpreter can ask to execute..
In general all steps are sent on establishing a web socket connection to the StepServer, followed by a 'STEPS_ALIGNED'.
However, it's also possible to publish a new step dynamically even after STEPS_ALIGNED has been sent

    {
      "type" : "PUBLISH_STEP"
      "stepId" : "123e4567-e89b-12d3-a456-426655440000"              # a_uuid_which_uniquely_identifies_step
      "chorusClientId" : "fusionWidgetTestClient"                    # Unique ID representing the client component
      "pattern" : "I type (.*) into the (.*) text field"             # a regular expression to match against step text in the feature files, may contain capture groups
      "isPending" : false                                            # mark a step as pending implementation, optional, if not present defaults to false
      "pendingMessage" : "this is not yet implemented"               # if a step is pending, explains why this is so, this is optional even if a step is marked pending
      "technicalDescription" : "exported by the class LoginDialog"   # May contain technical details which help to identify and describe the step to a developer, e.g. this may include implementing Class name,  line number if appropriate and available
    }

### STEPS_ALIGNED

Once all steps have been published, the Chorus client should send this message.
This message signals to the interpreter that the Chorus client is ready for testing to begin.

    {
        "type" : "STEPS_ALIGNED"
        "chorusClientId" : "fusionWidgetTestClient"               # Unique ID representing the client component
    }


### EXECUTE_STEP

The Chorus interpreter will send a Chorus client this message to ask for a step to be invoked.
Note, arguments are generated my matching the capture groups in the pattern against the step text in the feature file.
These will be sent as Strings - if required the client library should do type coercion into required types

    {
      "type" : "EXECUTE_STEP",
      "stepId" : "123e4567-e89b-12d3-a456-426655440000",           # UUID of the step to execute
      "executionID" : "2001251-1034",                              # A String identifier uniquely identifying this step execution
      "pattern" : "I type (.*) into the (.*) text field",          # Pattern associated with the step being executed
      "arguments" : [ "janick", "username" ],                      # Arguments, a List of String, one value per capture group in the pattern
      "timeoutPeriod" : 60,                                        # Number of seconds after which the interpreter will time out the step execution and fail the step, the client must respond within this timeframe
      "contextVariables" : {                                      # A map of Chorus Context variables conveying test state, initially supporting only fields of type Number, String or Boolean
        "loginId" : "Nick E",                                     # these variables are passed to the step implementation and may be referred to during the step execution
      }
    }


### STEP_SUCCEEDED

The Chorus client will send a this message back to the interpeter to signal the successful execution of a Step.
The contextVariables are sent back unchanged, unless the step implementation explicitly modifies or clears them

    {
      "type" : "STEP_SUCCEEDED",
      "executionId" : "2001251-1034",
      "chorusClientId" : "fusionWidgetTestClient"                    # Unique ID representing the client component
      "result" : "janick",               # Optional field, result is a short String representing a result of invoking the step which is shown in the interpreter output/test results
      "contextVariables" : {
        "loginId" : "Nick E",
      }
    }

### STEP_FAILED

The Chorus client will send a this message back to the interpreter to signal a failure while executing a Step.
This is used when an assertion fails (a condition being testing is false ) or when a technical problem or error condition prevents successful execution

    {
      "type" : "STEP_FAILED",
      "executionId" : "2001251-1034",
      "chorusClientId" : "fusionWidgetTestClient"                    # Unique ID representing the client component
      "description" : "No such text field exists",
      "errorText" : ""                               # Optional, in the case of an error condition preventing step success may be a stack trace or line number indication error location
    }

