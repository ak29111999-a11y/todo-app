import React, { useState, useEffect } from "react"; import TodoForm from "./TodoForm"; import TodoList from "./TodoList"; import "./App.css";

function App() { const [todos, setTodos] = useState(() => { const saved = localStorage.getItem("todos"); return saved ? JSON.parse(saved) : []; });

useEffect(() => { localStorage.setItem("todos", JSON.stringify(todos)); }, [todos]);

const addTodo = (text) => { const newTodo = { id: Date.now(), text, completed: false }; setTodos([newTodo, ...todos]); };

const toggleComplete = (id) => { setTodos( todos.map((todo) => todo.id === id ? { ...todo, completed: !todo.completed } : todo ) ); };

const deleteTodo = (id) => { setTodos(todos.filter((todo) => todo.id !== id)); };

return (

📝 React To-Do App
); }
export default App;

import React from "react"; import TodoItem from "./TodoItem";

function TodoList({ todos, toggleComplete, deleteTodo }) { if (todos.length === 0) { return

No tasks yet. Add one above!

; }
return (

{todos.map((todo) => ( ))}
); }
export default TodoList;

import React from "react";

function TodoItem({ todo, toggleComplete, deleteTodo }) { return ( <li className={todo-item ${todo.completed ? "completed" : ""}}> <span onClick={() => toggleComplete(todo.id)}>{todo.text} <button className="delete-btn" onClick={() => deleteTodo(todo.id)}> ✕ ); }

export default TodoItem;

body { background-color: #f4f7fa; font-family: "Segoe UI", sans-serif; margin: 0; padding: 0; }

.App { max-width: 500px; margin: 80px auto; background: white; padding: 30px; border-radius: 10px; box-shadow: 0 3px 8px rgba(0, 0, 0, 0.1); text-align: center; }

h1 { margin-bottom: 20px; color: #333; }

.todo-form { display: flex; gap: 10px; justify-content: center; }

.todo-form input { padding: 10px; width: 70%; border: 1px solid #ccc; border-radius: 5px; }

.todo-form button { padding: 10px 15px; background: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer; }

.todo-form button:hover { background: #0056b3; }

.todo-list { list-style: none; padding: 0; margin-top: 20px; }

.todo-item { display: flex; justify-content: space-between; background: #f8f9fa; margin: 8px 0; padding: 10px 15px; border-radius: 5px; transition: background 0.2s; }

.todo-item.completed span { text-decoration: line-through; color: gray; }

.delete-btn { background: none; border: none; color: red; font-size: 20px; cursor: pointer; }

.empty { color: #777; margin-top: 20px; }

import React, { useState } from "react";

function TodoForm({ addTodo }) { const [text, setText] = useState("");

const handleSubmit = (e) => { e.preventDefault(); if (!text.trim()) return; addTodo(text); setText(""); };

return (

<input type="text" placeholder="Enter a new task..." value={text} onChange={(e) => setText(e.target.value)} /> Add ); }
export default TodoForm;
