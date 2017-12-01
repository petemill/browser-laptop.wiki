__Note: this is based on a [work-in-progress branch](https://github.com/brave/browser-laptop/pull/11720) that is not yet merged to master / nightly.__

## Goals
- User-happiness with tab sorting
  -  More immediate visual feedback
  - More intuitive operations
  - No accidental tab detachments
    - Drag distance threshold before detaching allowed

## Minimum required functionality
_i.e. not reducing functionality compred with current version_

A tab should be able to:
- change position
- change tab-page
- detached from a window
- attached to any other window

## Aims
- Realtime tab position changes, during drag, with movement transition to new positions
- Vertical buffer during tab drag (i.e. mouse doesn't have to be over another tab)
- Drag past a threshold away from tabs to detach
- Detach is immediate, without releasing mouse during drag
- Dragging a window with a single-tab moves the window
- Dragging the tab of a single-tab window to a tab in another window attaches the tab to that window immediately, without releasing mouse, and to the tab position where the mouse is
- Tabs change page when dragging past the beginning or end of the tab strip, with a pause and visual feedback that the tab page will change (and has changed, after the pause)
