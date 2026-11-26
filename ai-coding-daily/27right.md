# 27 Right, 12 Wrong: Four Days of AI-Assisted Coding in Production Work

## What is this?

I have been using AI-assisted coding (VS Code, Claude Opus 5.5, Claude Haiku 5.5, GPT Luna 6) for the last few months. As a rule, I write code for production deploys: Golang microservices mainly, with a smattering of Django apps. These are typically production fixes or new features.

My workflow: I prompt (often over several iterations), the AI writes the code, and I review it. I read the responses, including the intermediate ones, and use git diff as my main check.

The AI gets it right most of the time, but it also introduced a significant number of bugs. AI-generated unit tests often check the code as written rather than the intent. Usually, reading the response to the prompt or reading the git diff is enough to catch the issue, but sometimes a problem slips through those guardrails.

I asked Copilot to keep a tally of how many times it executed my prompts correctly and how many errors it made over four days, Nov 16 to 19, 2026. GPT Luna 6 was the model used.

**Score: 27 right, 12 wrong, 69.2% correct**

A reusable review checklist is at the bottom.

## Score details

- The tally is manually maintained, not a standardized benchmark. It counts substantive outcomes, and a mistake followed by a successful correction can count as both a wrong and a right. The outcomes are not necessarily independent or equally severe.
- Copilot was quite hard on itself and counted some outcomes as failures. Even a harsh critic like me would have blamed an ill-defined prompt from me for some of those errors.
- But even Copilot says: **Most of these were preventable by better assistant-side checking; the optional user-side hints are not a claim that the user should have had to provide them.**

## Errors

Ten representative examples follow.

### Deployment and environment reviews

1. **Wrong deployment path.** While making changes to the deployment of a service, it erroneously made changes for a Kubernetes deployment, even though the service was deployed on a VM.
   - **Possible context:** State the target runtime (VM or Kubernetes) up front.
   - **Assistant-side prevention:** Trace the actual deployment entry point before making changes, rather than assuming the target runtime.

2. **Missed a production startup risk.** Failed to guard a new command-line option implemented in the development deployment, so it could reach a production binary that didn't recognize it yet.
   - **Possible context:** Include which build is deployed to each environment and any known version differences.
   - **Assistant-side prevention:** Check proposed flags against the binaries and deployment configurations for every affected environment.

3. **Applied a change too broadly.** Enabled a feature in every environment when the requirement was to enable it in only one.
   - **Possible context:** State the desired environment matrix explicitly.
   - **Assistant-side prevention:** Compare defaults and per-environment overrides before reviewing or changing configuration.

### Configuration reviews

4. **Removed settings still in use.** While cleaning up configuration, it removed settings that were still referenced by an earlier template or a related consumer.
   - **Possible context:** The request already called for comparing prior and current configuration and checking consumers; no extra wording should have been necessary.
   - **Assistant-side prevention:** Diff the old and new rendered configuration, then trace each removed setting into the application and its direct shared-library consumers.

5. **Removed settings without confirming external use.** Removed old configuration parameters without confirming whether anything outside the repository still used them.
   - **Possible context:** Name known external consumers if they aren't discoverable within the repository in scope.
   - **Assistant-side prevention:** Don't infer "unused" from no in-repository reference; verify consumers or mark the claim unverified before recommending removal.

6. **Overstated impact.** Described a change as having a wider effect than it actually did, without evidence for the scope.
   - **Possible context:** Describe the intended scope of the change up front.
   - **Assistant-side prevention:** Verify who and what a change actually touches before characterizing its impact, and mark unverified claims as such.

7. **Raised an inactive path as a risk.** In its response, it raised a risk about a code path that was actually disabled by configuration.
   - **Possible context:** Point to runtime values if they are generated dynamically or outside the repository.
   - **Assistant-side prevention:** Trace the actual condition and effective configuration before raising a path as a live risk.

8. **A tab character in YAML.** A tab character got into a YAML configuration change and deployment failed. I'm not sure whether it came from me or from the AI, but neither of us caught it beforehand.
   - **Possible context:** Asking for a whitespace-focused review or a diff check is a useful guardrail when whitespace is especially important.
   - **Assistant-side prevention:** Check whitespace and validate syntax (for example, lint the YAML) before presenting a configuration change, rather than focusing only on its semantics.
   - **Practical guard:** Tabs and spaces look identical in most diffs, so automate the check. Run `yamllint` in a pre-commit hook or CI, and set `indent_style = space` for YAML files in `.editorconfig`.

### Bookkeeping

9. **Reset the cumulative tally.** After being asked to preserve the score, it reconstructed the total from partial conversation context instead of carrying forward the previous one.
   - **Possible context:** No additional prompt should have been necessary once persistence was requested.
   - **Assistant-side prevention:** Load and update the authoritative saved tally before answering score questions.

10. **Denied that the tally file existed.** It said no saved score ledger existed, then found and verified the file after I challenged the claim.
    - **Possible context:** No additional prompt should have been necessary; persistence and the workspace instruction were already established.
    - **Assistant-side prevention:** Check the authoritative file before asserting whether a saved result exists.

## TL;DR

- The recurring improvement theme is evidence-first work: establish scope and environment, trace configuration through actual consumers and routes, check details and whitespace, and state uncertainty instead of overclaiming.

## Reusable review checklist

1. Establish the target runtime, branch, and environments.
2. Compare old and new configuration.
3. Trace each changed or removed setting to its actual consumers and route behavior.
4. Check whitespace.
5. Separate verified findings from assumptions.
6. Don't call a setting unused, or a change globally impactful, without evidence.
7. Don't compare a score to a norm without a representative baseline.
