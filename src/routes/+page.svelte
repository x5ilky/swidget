<script lang="ts">
    import { BaseDirectory } from "@tauri-apps/api/path";
    import * as path from '@tauri-apps/api/path';
    import { create, exists, readFile, readTextFile, writeTextFile, mkdir } from '@tauri-apps/plugin-fs';
    import { onMount } from "svelte";

    let time = $state(new Date());

    const pad = (n: any) => String(n).padStart(2, "0");
    let timestr = $derived(`${pad(time.getHours())}:${pad(time.getMinutes())}:${pad(time.getSeconds())}`);

    // format helper


    let menu = $state("main");

    type Task = {
        title: string;
        hsv: [number, number, number];
        time: number;
    };
    let tasks = $state<Task[]>([]);

    let activeTask = $state<Task | null>(null);
    let taskStarted = $state(Date.now());

    let taskDiff = $state("0s");

    let currentInput: string[] = $state([]);
    let modalOpen = $state(false);
    let modalElem = $state<HTMLDivElement>();
    let modalResolve = (v: string) => {};

    async function save() {
        if (activeTask !== null)
            activeTask.time = Date.now() - taskStarted;
        await mkdir('dummy', { baseDir: BaseDirectory.AppData, recursive: true });
        const file = await create('tasks.json', { baseDir: BaseDirectory.AppData });
        await file.write(new TextEncoder().encode(JSON.stringify(tasks)));
        await file.close();
    }
    async function load() {
        if (await exists(await path.join(await path.appConfigDir(), "tasks.json"))) {
            try {
                const da = await readTextFile("tasks.json", { baseDir: BaseDirectory.AppData });
                tasks = JSON.parse(da);
            } catch {
            
            }
        }
    }
    const actions = {
        "t": {
            "n": async () => {
                const taskTitle = await openModal("Task Title:");
                tasks.push({
                    title: taskTitle,
                    hsv: [Math.random() * 360, 0.68, 0.89],
                    time: 0
                });
                
                await save();
            },
            "l": async () => {
                menu = "list-actions";
                currentInput = [];
            },
            "s": () => {
                menu = "choose-actions";
                currentInput = [];
            },
            "c": () => {
                if (activeTask === null) return;
                tasks.splice(
                    tasks.findIndex(a => a === activeTask), 1);
                activeTask = null;
                save();
            },
            "p": () => {
                if (activeTask === null) return;
                activeTask.time = Date.now() - taskStarted;
                activeTask = null;
                save();
            }
        },
        "d": {
            "s": async () => {
                await save();
            },
            "l": async () => {
                await load();
            }
        }
    };

    let currentAction = actions;

    function openModal(prompt: string) {
        modalOpen = true; 
        (modalElem!.children[0] as HTMLInputElement).placeholder = prompt;
        modalElem!.style.display = "block";
        (modalElem!.children[0] as HTMLInputElement).focus();
        return new Promise<string>(res => {
            modalResolve = res;
        })
    }
    function closeModal() {
        modalElem!.style.display = "none"
        modalOpen = false;
        modalResolve((modalElem!.children[0] as HTMLInputElement).value);
        (modalElem!.children[0] as HTMLInputElement).value = "";
    }
    function startTask(idx: number) {
        if (idx >= tasks.length) return;
        activeTask = tasks[idx];
        taskStarted = Date.now() - activeTask.time;
        taskDiff = formatTime(Date.now() - taskStarted);
    }
    function formatTime(stamp: number) {
        if (stamp < 60*1000) {
            return `${Math.floor(stamp / 1000)}s`;
        }
        if (stamp < 60*60*1000) {
            return `${Math.floor(stamp / 60*1000)}m ${Math.floor(stamp / 1000)}s`;
        }
        return `${Math.floor(stamp / 60*60*1000)}h ${Math.floor(stamp / 60*1000)}m`;
    }

    onMount(async () => {
        await load();
    });

    onMount(() => {

        const interval = setInterval(() => {
            time = new Date();
            taskDiff = formatTime(Date.now() - taskStarted);
        }, 1000);
        const interval2 = setInterval(() => {
            save()
        }, 10000);

        const listener = async (e: KeyboardEvent) => {
            if (!modalOpen) {
                if (menu === "list-actions") {
                    menu = "main"
                    return;
                }
                if (menu === "choose-actions") {
                    const keys = "0123456789".split("");
                    if (keys.includes(e.key)) {
                        menu = "main";
                        startTask(parseInt(e.key))
                    } else {

                    }
                    return;
                }
                if (currentAction == actions) {
                    currentInput = [];
                }
                if (e.key in currentAction) {
                    currentInput.push(e.key);
                    currentAction = (<any>currentAction)[e.key];
                    if (typeof currentAction === "function") {
                        setTimeout(async () => {
                            await (currentAction as any)();
                            currentAction = actions;
                        }, 0)
                    }
                } else {
                    currentAction = actions;
                }
            } else {
                if (e.key === "Enter") {
                    closeModal();
                }
            }
        }
        document.addEventListener("keypress", listener)
        const beforeUnload = () => {
            save();
        }
        window.addEventListener("beforeunload", beforeUnload);
   

        return () => {
            clearInterval(interval); // cleanup
            clearInterval(interval2); // cleanup
            document.removeEventListener("keypress", listener)
            window.removeEventListener("beforeunload", beforeUnload)
        }
    });
</script>

<main class="container">
    <div class="navbar" data-tauri-drag-region>
        {#if menu === "main"}
            <span class="time">{timestr}</span>
            {#if activeTask === null}
            <span class="active-task">no task active</span>
            {:else}
            <span class="active-task" style={`background-color: hsl(${activeTask.hsv[0]}deg ${activeTask.hsv[1]*100}% ${activeTask.hsv[2]*100}%);`}>{activeTask.title}</span>
            {/if}
            <div class="left">
                {#if activeTask !== null}
                <span class="task-timer">&#xf017&nbsp;{taskDiff}</span>
                {/if}
                <span class="action">
                    {#each currentInput as i}
                        <span class="action-inner">
                            {i}
                        </span>
                    {/each}
                </span>
            </div>
            <div class="input" bind:this={modalElem} style="display: none;">
                <input type="text" class="input-inner" placeholder="Title here:">
            </div>
        {:else if menu === "list-actions"}
            {#each tasks as task}
                <span class="task-display" style={`background-color: hsl(${task.hsv[0]}deg ${task.hsv[1]*100}% ${task.hsv[2]*100}%);`}>
                    {task.title}
                </span>
            {/each}
        {:else if menu === "choose-actions"}
            {#each tasks as task, i}
                <span class="task-display" style={`background-color: hsl(${task.hsv[0]}deg ${task.hsv[1]*100}% ${task.hsv[2]*100}%);`}>
                    {i}: {task.title}
                </span>
            {/each}
        {/if}
    </div>
</main>
<div class="bottom"></div>

<style>
    @font-face {
        font-family: Iosevka;
        src: url(https://github.com/ryanoasis/nerd-fonts/raw/refs/heads/master/patched-fonts/IosevkaTerm/IosevkaTermNerdFont-Regular.ttf);
    }
    :global(body) {
        margin: 0;
        pointer-events: none;
        font-family: Iosevka, "IosevkaTerm NF", Consolas, monospace;
        color: #222;
    }
    .input {
        position: absolute;
        left: 50%;
        top: 50%;
        transform: translate(-50%, -50%);
        width: 80%;
        height: 80%;
        background-color: #3e4345;
        border-radius: 8px;
    }
    .left {
        margin-left: auto;
        display: flex;
        flex-direction: row;
        gap: 8px;
    }
    .input-inner {
        width: 100%;
        height: 100%;
        outline: none;
        border: none;
        border-radius: 8px;
        font-size: 1.5rem;
        font-family: "IosevkaTerm NF", Consolas, monospace;
        background-color: inherit;
        color: #ccc;
        box-sizing: border-box;
        padding: 4px;
        padding-left: 8px;
        padding-right: 8px;
    }
    .time {
        background-color: #898fa3;
        padding: 2px;
        padding-left: 5px;
        padding-right: 5px;
        border-radius: 4px;
    }
    .active-task {
        background-color: #a89999;
        padding: 2px;
        padding-left: 5px;
        padding-right: 5px;
        border-radius: 4px;
    }
    .task-timer {
        background-color: #f2db27;
        padding: 2px;
        padding-left: 5px;
        padding-right: 5px;
        border-radius: 4px;
        margin-left: auto;
    }
    .action {
        display: flex;
        flex-direction: row;
        gap: 8px;
    }
    .action-inner {
        background-color: #de971d;
        padding: 2px;
        padding-left: 5px;
        padding-right: 5px;
        border-radius: 4px;
    }
    .task-display {
        background-color: #085e22;
        padding: 2px;
        padding-left: 5px;
        padding-right: 5px;
        border-radius: 4px;
    }
    .navbar {
        position: relative;
        pointer-events: auto;
        width: 100vw;
        height: 36px;
        background-color: #27282b;
        border-radius: 8px 8px 0px 0px;
        display: flex;
        flex-direction: row;
        gap: 8px;
        box-sizing: border-box;
        padding-left: 8px;
        padding-right: 8px;
        align-items: center;
        padding-top: 2px;
    }

    .bottom {
        pointer-events: auto;
        position: absolute;
        bottom: 0px;
        width: 100vw;
        height: 4px;
        background-color: #16171a;
        border-radius: 8px 8px 0px 0px;
    }
</style>
