This section outlines potential improvements and enhancements that can be made to SpaceZilla in future iterations. The goal is to preserve the current architecture while refining performance, usability, and reliability across the system.



### Architectural stability
Any future development should maintain the existing architecture and containerized design.  
For details on the current system structure, see the [[Architecture and design]] page.

---

### Potential enhancements

- **Improved file search algorithm**  
  The current search logic can impact performance when handling large directories.  
  A more efficient indexing or asynchronous search system would reduce UI delays.

- **Queue management improvements**  
  Adding a way to clear or reset the file queue would give users more control during long transfer sessions.

- **Enhanced contacts list implementation**  
  Currently, a node requires a preexisting receiver entry to start correctly.  
  Without it, the RC file may load incorrectly.  
  Ideally, users should only need to enter receiver information in the contacts list, without requiring a pre‑created node entry.

---

### Long‑term considerations
Future work should continue to prioritize:

- Stability of the containerized ION environment  
- Reducing first‑time startup overhead  
- Improving user experience in the Node Picker and main UI  
- Ensuring cross‑platform consistency  

These improvements will help SpaceZilla scale more effectively and remain maintainable as new features are added.

---

## Next steps
After reviewing the Future Work page, you may want to continue with:

* [[Architecture and design]] — current system structure and containerized workflow  
* [[Development guide]] — how to build, run, and extend SpaceZilla  
* [[Feature development guide]] — how to safely add new features to the system  

These pages provide the context needed to understand how future enhancements can be integrated into the existing architecture.
