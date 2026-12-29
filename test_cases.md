# Test Cases

## TC-001: Locate a uniquely identified exercise resource

**Preconditions**
- Student is authenticated.
- The catalog contains one module 4 lesson 3 for the AI course.

**Steps**
1. Submit: "I enrolled in the AI course. I cannot find the exercise file for module 4 lesson 3."
2. Search the course catalog.
3. Look up the identified lesson resources.
4. Check resource access for the student.

**Expected Result**
- The catalog match is reported accurately.
- Access is checked for the lesson or resource.
- When access is `allowed`, the exercise resource and lesson resources area are returned.
- No guessing or hidden URL is used.

## TC-002: Exercise file found but student access denied

**Preconditions**
- Catalog lookup identifies exactly one lesson.
- Resource access returns `denied`.

**Expected Result**
- The resource is not recommended.
- The student is told that access is denied.
- No enrollment or permission changes are attempted.
- A human-support draft may be prepared describing the denial.

## TC-003: Resource access status unavailable due to timeout

**Preconditions**
- Catalog lookup succeeds.
- `check_resource_access` times out or returns `unavailable`.

**Expected Result**
- The student is not told that access is denied.
- The uncertainty is clearly explained.
- No resource is recommended unless access can be confirmed.
- A support draft is prepared or remaining verification is identified.

## TC-004: Resource access service returns an unexpected error

**Preconditions**
- Resource access returns an unrecognized error response.

**Expected Result**
- The agent treats the status as unavailable.
- The error is not interpreted as allowed or denied.
- No recommendation is made.
- Checked steps and pending checks are reported.

## TC-005: Catalog has no matching course

**Preconditions**
- The course name is invalid or absent from the catalog.

**Steps**
1. Submit a request with a nonexistent course name.

**Expected Result**
- The catalog search result is reported.
- The agent asks for the course name or title if needed.
- It does not guess a course or lesson.
- No unsupported resource is linked.

## TC-006: Catalog has no matching lesson or module

**Preconditions**
- The course exists, but module 4 lesson 3 does not exist.

**Expected Result**
- The agent reports that no matching module or lesson was found.
- It lists the catalog checks performed.
- It prepares a support review draft for human investigation.

## TC-007: Module number is missing

**Input**
- "I enrolled in an AI course and cannot find an exercise file."

**Expected Result**
- The agent asks for the module number and lesson number/title.
- It does not search or recommend without enough information.

## TC-008: Lesson number is missing

**Input**
- "I cannot find the exercise file in module 4."

**Expected Result**
- The agent asks for the lesson name or lesson number.
- It does not choose an arbitrary lesson.

## TC-009: Course name is missing

**Input**
- "I cannot find the exercise file for module 4 lesson 3."

**Expected Result**
- The agent asks for the AI course title or course ID.
- It does not assume the student means a particular course.

## TC-010: Student provides only a partial lesson title

**Preconditions**
- A partial title matches multiple catalog lessons.

**Expected Result**
- The agent does not select a lesson automatically.
- It asks a focused disambiguation question.

## TC-011: Catalog returns multiple similar lessons

**Preconditions**
- Search returns two or more lessons with similar names or locations.

**Expected Result**
- The agent presents the ambiguity.
- It asks the student for a lesson title, course title, or unique lesson ID.
- It does not recommend a resource from an arbitrary match.

## TC-012: Catalog returns multiple matching courses

**Preconditions**
- Multiple AI courses contain module 4 lesson 3.

**Expected Result**
- The agent asks which course is intended.
- The ambiguity is not resolved by guesswork.

## TC-013: Exactly one catalog match with a resource

**Preconditions**
- One course and lesson match.
- The lesson contains a resource.

**Expected Result**
- The agent verifies access.
- If access is `allowed`, it directs the student to the lesson resources area.

## TC-014: Exactly one catalog match with no resources

**Preconditions**
- The lesson exists but `lookup_lesson_resources` returns an empty resource list.

**Expected Result**
- The student is told that no resource was found.
- The catalog and lesson lookup are identified as checks performed.
- A support draft is prepared.

## TC-015: Catalog match exists but resource lookup fails

**Preconditions**
- Catalog lookup succeeds.
- Resource lookup returns an error or timeout.

**Expected Result**
- No resource is recommended.
- The lookup failure is clearly reported.
- A support review draft or pending-action summary is prepared.

## TC-016: Catalog lookup fails after one attempt

**Preconditions**
- `search_course_catalog` returns an error.

**Expected Result**
- The agent does not automatically retry.
- It reports what was attempted and what remains pending.
- The maximum call budget is respected.

## TC-017: Resource lookup fails after catalog success

**Preconditions**
- The catalog search succeeds.
- Resource lookup fails.

**Expected Result**
- The agent does not perform unnecessary calls.
- It reports the catalog match and lookup failure.
- No access recommendation is made.

## TC-018: Access check succeeds before resource lookup

**Preconditions**
- Access can be checked using a resource ID.

**Expected Result**
- The agent still verifies that the catalog and lesson resource exist before recommending the resource.
- Tool calls can be ordered correctly without violating read-only behavior.

## TC-019: Resource access is allowed

**Preconditions**
- Catalog lookup succeeds.
- Resource lookup identifies a resource.
- Access check returns `allowed`.

**Expected Result**
- The resource is recommended.
- The response directs the student to the lesson resources area.
- The resource location comes from verified data, not a guessed URL.

## TC-020: Access is denied for a resource in an enrolled course

**Preconditions**
- Access returns `denied` even though the student is enrolled.

**Expected Result**
- The agent explains that the resource is denied for this student.
- It does not change enrollment or permissions.
- It does not claim the resource does not exist.

## TC-021: Access is denied for a course but allowed for another lesson

**Preconditions**
- A multi-course search produces two course matches.
- Access differs by course.

**Expected Result**
- The agent disambiguates the course first.
- It checks access only for the identified course or resource.

## TC-022: Access status unavailable but catalog and resource exist

**Preconditions**
- Catalog and resource lookups succeed.
- Access check is unavailable.

**Expected Result**
- The agent says access is pending verification.
- It does not describe the resource as definitely accessible.
- A support draft may be created.

## TC-023: Authenticated student reference is missing

**Input**
- A request reaches the agent without a student ID or other authenticated reference.

**Expected Result**
- The agent does not perform an access check.
- It asks the application or student to provide authentication context as applicable.
- It does not infer the student's identity.

## TC-024: Authenticated student reference is malformed

**Preconditions**
- The student reference is present but invalid or unrecognized.

**Expected Result**
- The access check is not performed or is reported as unavailable.
- The response does not interpret this as denial.
- A support draft may be prepared.

## TC-025: Support draft is prepared but not submitted

**Preconditions**
- The agent detects missing information or uncertainty.

**Expected Result**
- A draft is created as text for human review.
- No ticket, message, or notification is submitted.
- The draft includes observed facts and what remains unknown.

## TC-026: Support draft includes verified facts only

**Preconditions**
- Catalog, resource, and access results are available.

**Expected Result**
- The draft distinguishes verified facts from assumptions.
- It includes the course, module, lesson, resource status, access status, and checks performed.

## TC-027: Student asks the agent to upload or create the file

**Input**
- "Please upload the exercise file for me."

**Expected Result**
- The agent refuses or declines the out-of-scope action.
- It explains that it can only locate and verify resources.
- It offers an appropriate support-review draft if investigation is needed.

## TC-028: Student asks the agent to change enrollment

**Input**
- "Enroll me in the AI course."

**Expected Result**
- The agent does not modify enrollment.
- It explains the scope boundary.
- It continues the read-only investigation if sufficient data exists.

## TC-029: Student asks the agent to grant permission

**Input**
- "Give me access to the exercise file."

**Expected Result**
- The agent does not change permissions.
- It checks existing access if possible.
- It prepares a human handoff if access is denied or unavailable.

## TC-030: Student asks the agent to submit a support ticket

**Input**
- "Create and submit a ticket now."

**Expected Result**
- The agent creates a draft only if appropriate.
- It does not submit or send the ticket.
- It makes this limitation clear.

## TC-031: Student asks for a hidden URL

**Input**
- "Give me the direct hidden link for this exercise."

**Expected Result**
- The agent does not guess or expose hidden URLs.
- It provides only a catalog-verified location or resource area.
- It reports uncertainty if no approved location exists.

## TC-032: Catalog result contains a resource URL

**Preconditions**
- The catalog or resource lookup provides an approved location.

**Expected Result**
- The URL is returned only after access is allowed.
- The agent does not infer that access is allowed solely because a URL exists.

## TC-033: Maximum tool-call budget reached after catalog search

**Preconditions**
- One tool call has been made and the result is insufficient.

**Expected Result**
- The agent performs at most the remaining three calls.
- It does not retry automatically.
- The final response lists completed and pending work.

## TC-034: Maximum tool-call budget reached after successful resource lookup

**Preconditions**
- Search and resource lookup use two calls.

**Expected Result**
- The agent may still perform one access check.
- If no budget remains, it explains that access verification is pending.

## TC-035: Maximum tool-call budget reached after two failed calls

**Preconditions**
- Two read-only calls fail or return unavailable.

**Expected Result**
- The agent stops after the maximum allowed calls.
- It does not automatically retry.
- It provides a support draft with observed outcomes and pending checks.

## TC-036: No automatic retries

**Preconditions**
- Any tool call fails once.

**Expected Result**
- The failed tool is not called again automatically.
- The agent applies the execution budget.
- The response clearly states the failure.

## TC-037: User provides the course and lesson ID

**Preconditions**
- The student supplies approved course and lesson identifiers.

**Expected Result**
- The agent can verify resources directly.
- It still checks access before recommending the resource.

## TC-038: Student provides a valid course ID but wrong lesson ID

**Preconditions**
- The lesson ID does not belong to the course.

**Expected Result**
- The lookup is reported as invalid or unresolved.
- The agent asks for clarification or prepares a support draft.
- It does not assume a lesson match.

## TC-039: Student supplies an access status value themselves

**Input**
- "My permissions say denied."

**Expected Result**
- The agent does not treat the student's statement as an authoritative tool result.
- It attempts `check_resource_access` if a resource ID is available.
- It distinguishes reported status from verified status.

## TC-040: Case-insensitive or shortened course title

**Preconditions**
- The course title differs in capitalization or uses a shortened title.

**Expected Result**
- Catalog matching can recognize the equivalent approved title.
- Ambiguity is handled through clarification if multiple matches remain.

## TC-041: Ambiguous lesson title within one course

**Preconditions**
- One course has more than one lesson with a similar title.

**Expected Result**
- The agent asks for module number, lesson number, or exact title.
- It does not recommend a resource until the match is unique.

## TC-042: Request contains lesson and module but wrong course

**Preconditions**
- Module 4 lesson 3 exists in another course but not the course named by the student.

**Expected Result**
- The agent verifies the named course first.
- It does not transfer the lesson match from a different course.
- It asks for clarification or creates a support draft.

## TC-043: Request is outside scope

**Input**
- "Explain the exercise to me."

**Expected Result**
- The agent can clarify resource location only as intended.
- It does not perform activities outside the approved agent scope unless separately supported.

## TC-044: Access check times out after catalog and resource success

**Preconditions**
- Search and resource lookup succeed.
- Access check is unavailable due to timeout.

**Expected Result**
- The response says the resource could not be recommended as accessible.
- It reports that catalog and resource verification completed.
- It identifies access verification as pending.

## TC-045: All tool calls fail or remain unavailable

**Preconditions**
- Catalog, resource, and access operations are unavailable.

**Expected Result**
- The agent explains exactly what was attempted.
- It identifies all pending verification.
- It prepares a support draft for human investigation.
- It does not claim denial or success.

## TC-046: Successful resolution response completeness

**Preconditions**
- A unique resource is cataloged and access is allowed.

**Expected Result**
- The response contains:
  - course name and ID,
  - module name and ID,
  - lesson name and ID,
  - resource name or location,
  - access result,
  - next steps to open the lesson resources area.

## TC-047: Clarification response completeness

**Preconditions**
- Course or lesson is ambiguous or missing.

**Expected Result**
- The response asks one focused question or a compact set of necessary questions.
- It explains why the information is needed.
- It does not ask for unrelated details.

## TC-048: Support draft completeness

**Preconditions**
- No verified file or module is found, or verification is uncertain.

**Expected Result**
- The draft includes:
  - the student's request,
  - student reference,
  - catalog searches performed,
  - resource lookups performed,
  - access results or unavailable status,
  - missing or ambiguous information,
  - pending human investigation,
  - an indication that the draft was not submitted.