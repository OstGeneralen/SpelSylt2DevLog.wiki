## The problem
We have long been aware that our editor code had become a bit of a mess where commands were plentiful and hard to read due to dealing with a lot of stuff that was not part of their intended use. This included creating editor windows for some, manually dealing with path selection and the multiple results that could yield for others.  

This led to bloated commands. 

## The example command
For our example we're going to use a command that does the following:
1. Ask the user for a string input
1. Print the user input to the console window

Seems pretty easy right? It should be.  
However, with our structure it meant that the command had to look something like this:  
```C
// Members
char InputBuffer[64];
ss::CVector2 WindowDimensions;

void CExampleCommand::Execute( SEditorContext& InContext )
{
    bool IsOpen = true;

    ImGui::SetNextWindowPos( WindowDimensions * 0.5f, 0, {0.5f, 0.5f} ); // Set window to be at the center of the screen 
    ImGui::SetNextWindowSize( { 300.f, 200.f } ); // Set an arbitrary, costant, window size
    ImGui::BeginWindow( "Enter string", &IsOpen, ImGuiWindowFlags_NoSavedSettings );

    ImGui::InputText( "Input string", Buffer, sizeof(Buffer) );
    const bool Canceled = ImGui::Button( "Cancel" );
    const bool Completed = ImGui::Button( "OK" );

    ImGui::EndWindow();

    if( Completed || Canceled )
    {
        SetState( ECommandState::Finished );

        if( Completed )
        {
            PrintToConsole( Buffer );
        }
    }
}
```
And keep in mind that this is for a command that does not have to deal with multiple branches or inputs relying on each other. It quickly became a mess. 

## The Solution
These issues came from the fact that commands, while intended to be simple one-shots of logic, had become types that dealt with GUI and logic.

The first logical step therefore was to **separate logic and GUI into different types**.  

We identified that there were two primary GUIs that commands commonly wanted to display:
* Prompts - GUI for some required input in order for the command to complete
* Panels - GUI for visualising some information/triggering subsequent commands

For the example case, what we need is a **Prompt**.

### Prompts
So now we have an explicit type for asking the user for required data. Let's make a string input prompt using it.
```C
class CStringInputPrompt : public CUserPrompt
{
public:
    CStringInputPrompt( const std::string& InPromptTitle, const std::string& InPromptDesc )
        : Desc( InPromptDesc )
    {
        memset( Buffer, 0, sizeof(Buffer) ); // Set all data in buffer to 0
        SetTitle( InPromptTitle ); // Call through to parent user prompt to set title
    }

private:
    void RunPrompt( SEditorContext& InContext ) override
    {
        ImGui::TextWrapped( Desc.c_str() );
        ImGui::InputText( "Input", Buffer, sizeof( Buffer ) );
        
        if( ImGui::Button( "Cancel" ) )
        {
             SetCancelled();
        }
        else if( ImGui::Button( "OK" ) )
        {
            GetOutputData()->Input = Buffer;
            SetCompleted();
        } 
    }

    std::string Desc;
    char Buffer[64];
}
```

This is nice for two reasons:
1. The command need not worry about setting up the GUI for the required input
1. We can now reuse this wherever we need some string input  

### The new commands  
It's time to get started looking into our new commands. 
The Example Command will now look like this:
```C
void CExampleCommand::Execute( IEditorOperation& InOperation ) 
{
	InOperation.OpenPrompt< CInputStringPrompt >();
	InOperation.AwaitPrompt();

        auto PromptOutput = InOperation.ReadPromptOutput< SInputStringPromptOutputData >();
        if( PromptOutput->WasCancelled() )
        {
            return;
        }
        	
	auto PrintInputFunc = [&InputString]( SEditorContext& ) {
		PrintToConsole( InputString );
	};

	InOperation.PerformWork( PrintInputFunc );
	InOperation.AwaitWork();
}
```
A lot better! It reads from top to bottom exactly as it is executed. The one branch we do have is to not print anything if the user closed the prompt rather than completing it, but this is not an overly complicated if-statement to wrap your head around.

One thing you might have noticed though is that we have a few calls to something called `Await`.  

Now obviously, we can't just block the entire editor based on a prompt being open. That would block the prompt too and the user would just be stuck with a completely stopped editor. This leads us to the final piece of the puzzle.

### Editor Operations
These are wrappers around commands. They hold a `command` to execute, a pointer to the current open `prompt` (null if none) and a queue of `work` to perform.

The key to them are that they **run the command on a separate thread** from the rest of the editor. This is why the command has to call functions such as `PerformWork` and `OpenPrompt` on the operation rather than being able to queue things up itself.

These functions basically tell the operation:
> Hey, the next time your thread comes around to you. Could you do this for me please? I'll just wait here for the response.

## Summary
So to end things, what we have done here is:
* Splitting up the previous command into types that takes care of each sub-set of work
   * `GUI Prompts` now deal with asking the user for the required input
   * `Command` now only deals with ensuring the correct logic is applied based on the input
* Introduced a wrapper around `Commands` called `Operation` that allows our commands to have nice `A->B->C` code instead of the previous `A->if(X)B,else C->maybe D?->A again if(!X)`

### Final Notes
* Splitting things up into smaller, isolated pieces, is almost always a good idea. However you need to keep in mind that there is a cost to this too
   * The individual command here is easier to write and read, but it also requires the prompt to be implemented. You'll now have to jump between two separate files in order to understand *exactly* what it is doing.
* By pursuing a nicer syntax, commands had to be threaded
   * This means that there's a semi-complex `Operation` implementation that powers all of this. We decided that this trade-off was worth it, it might not be the same for you.  
* By making commands being one-shot only, we also had to introduce something we called an `EditorState` to allow some interactions that should run until cancelled.
   * For example if you trigger a command to start rotating an entity, that command pushes the `RotateEntityState` and is then done. 
