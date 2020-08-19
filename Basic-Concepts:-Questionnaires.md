## Questionnaires
A questionnaire is one of the core object types in the SDLT. When we refer to a questionnaire this can mean in the context of a pillar, a tasks and a standalone task.

A questionnaire is that, a series of questions given to the user where they are asked to provide answers or information that is stored against the submission. 

_Note: In the administration panel, there is a tab called `Questionnaires`. This relates to those questionnaire objects that are available for linking to a Pillar, not the type Questionnaire._

#### Order of Questions
When a user is working through a questionnaire, they must do so in a chronological order. This is because the user flow is determined by how the questions are answered. The SDLT can skip questions with some basic logic that allows the user to only ask the necessary questions (quickest path first philosophy).

For example, if the SDLT asks the user if the deliverable will have a public facing interface (e.g. web service) and the user answers "No", then the SDLT can skip the questions and tasks relating to the external facing interface.

A user can click on a question title in the left hand list and go back to change answers, but they cannot click forward.

#### Basic Question Structure
Every question will have a `Title`, `Heading` and `Description`.

* The title is the text that will be displayed in the menu on the left.
* The heading is the bold text displayed at the top of the question (default blue font).
* The description is the text displayed below the heading in a standard font (default black font).

#### Question Types
When the admin is creating questions, these can be of either `action` or `input` types.

An `action` type question is one that has buttons for the user to press. These are typically closed questions (yes/no) and do not require any extra information from the user. An action type question will have one or more actions assigned to it. Each action can either finish the questionnaire, continue to the next question, skip ahead to a specific question and/or spawn tasks. Action type questions are the only type that can spawn tasks. A task is assigned to an action and will be allocated to the submission if the user selects that action. 

An `input` type question is one that solicits information from the user. It will have one or more fields provided to the user and they will be asked to enter information. Input type questions cannot have tasks or actions assigned to them. Input type questions that are radio (single selection) or checkbox (multiple selection) can have risks associated with them and are used as part of a risk questionnaire.

#### Questionnaire Results
Where the questionnaire is a task on a submission, it's possible to have it return a result. This can be used to storage a singular piece of information against the submission for later use/review. The primary use-case for this within the default SDLT is storing the Information Classification for a deliverable based on the user answering a couple of yes/no (action) questions.