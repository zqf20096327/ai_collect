[English](README.md) | [Русский](README.ru.md) | [中文](README.zh-CN.md)

# LUWRAIN Core

LUWRAIN Core is the kernel-level foundation of LUWRAIN, an accessibility-first, cross-platform environment for blind and visually impaired people.
LUWRAIN is written in Java and helps developers build applications that are accessible by design.
This repository contains the shared core, including the area model and the harness infrastructure that turns accessible applications into a native environment for AI.

## What makes LUWRAIN a native harness for blind users?

LUWRAIN is designed around areas rather than around purely visual widgets.
An area can show lines, report the current position of its hot point, handle input events and answer queries about its state.

For a blind user, these mechanisms provide the same information through speech or braille that a sighted user sees on the screen.
For an AI model, the same mechanisms become a channel for observing the working environment and acting inside it.

In other words, accessibility and AI controllability share the same infrastructure.
A system that can describe itself to a human can describe itself to a LLM as well.

## Repository scope

This repository contains LUWRAIN Core, not the entire LUWRAIN platform.
It provides the fundamental pieces used by all applications:

- areas, events, hot points and selection regions;
- the ```Luwrain``` facade;
- the strict UI threading model;
- the chat and tool interfaces that form the AI harness.

## Harness architecture

The interaction is built from several layers.

1. The LUWRAIN core provides areas, events, hot points, the ```Luwrain``` facade and threading rules.
2. The chat, implemented by ```AreaAiChat```, keeps the dialog history and connects a language model through LangChain4j.
3. The ```AreaAiOperations``` interface separates the universal chat from a concrete area.
4. Concrete implementations, such as ```EditAreaAiOperations```, expose editor operations as model tools.

The chat remains the same for any application.
Only the tool set changes through ```AreaAiOperations```.
If a table, file-list or browser area appears later, it can implement the same interface, and the model gains new capabilities without any changes to the chat.

## Request flow

When the user enters a message, the following happens.

1. The message reaches the input handler of the console area.
2. The chat starts a model request in a background thread, because model calls can be slow and must not block the interface.
3. The model receives the dialog history, the system message and the list of available tools.
4. If the model decides to use a tool, the corresponding executor is called.
5. The executor runs on the UI thread, because LUWRAIN Core requires all area access and modifications to happen there.
6. The tool result returns to the model as a normal tool message.
7. The model produces the final answer.
8. The answer is shown to the user, and the chat updates its messages on the UI thread.

This loop lets the model do real work inside the environment, read the result and refine its next steps.

## Tools as actions over the environment

Each tool consists of a specification and an executor.
The specification tells the model what the tool does and which parameters it accepts.
The executor performs the real action over an area.
For example, a text-insertion tool receives a line number, a position and the text, then creates and applies a change to the editable content.

Tools do not return arbitrary strings.
They rely on the same area and hot-point model as the regular user interface.
As a result, model actions have the same guarantees and restrictions as actions performed by a human LUWRAIN user.

## Example

A user edits a document and has a chat open next to it.
The model receives the tools of that editor.
The user asks: "Read the selected fragment and rewrite it shorter."
The model gets the selection boundaries, reads the text, creates a shorter version and inserts it through the text-changing tool.

No special AI editor is required.
An ordinary editor only needs to provide an ```AreaAiOperations``` implementation, and the same universal chat starts working with it.

## Threading and safety

The architecture deliberately separates slow model work from fast interface operations.
Model requests run in a background thread through ```Luwrain.executeBkg```.
This prevents the interface from freezing while waiting for a response.

All area operations run on the UI thread through ```Luwrain.runUiSafely```.
This matches the strict threading model of LUWRAIN Core: areas cannot be read or modified from arbitrary threads.
Tools such as ```EditAreaAiOperations``` follow the same rule.
They wrap an action in a task, send it to the UI thread and wait for completion.
Errors are caught, logged and returned to the model as an exception message.

This approach keeps the environment consistent while allowing the model to work asynchronously.

## From accessibility-first to AI-ready

LUWRAIN was designed accessibility-first for blind users.
LUWRAIN Core keeps that foundation and uses it directly as a harness.
The more areas provide their own tools, the wider the model's capabilities become.
In LUWRAIN, an accessible application is already an AI-controllable application.

