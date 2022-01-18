回溯算法：
迷宫回溯：
1. 首先声明一个二维数组const maze: number[][]作为矩阵迷宫，1表示可通过，0表示不能通过
2. 然后初始化一个solution: number[][]作为解决方案，最初全部初始化为0，之后路径可用赋值为1
```
export function ratInAMaze(maze: number[][]) {
    const solution: number[][] = []

    for (let i = 0; i < maze.length; i++) {
        solution[i] = []
        for (let j = 0; j < maze[i].length; j++) {
            solution[i][j] = 0
        }
    }

    if (findPath(maze, 0, 0, solution) === true) {
        return solution
    }

    return "NO PATH FOUND"
}
```
3. findPath函数递归调用，出口是走到矩阵的最后一格
```
export function findPath(maze: number[][], x: number, y: number, solution: number[][]) {
    const n = maze.length

    if (x === n - 1 && y === n - 1) {
        // 出口
        solution[x][y] = 1
        return true
    }

    if (isSafe(maze, x, y) === true) {
        solution[x][y] = 1
        // 继续检查右边一格
        if (findPath(maze, x + 1, y, solution)) {
            return true
        }
        // 检查下面一格
        if (findPath(maze, x, y + 1, solution)) {
            return true
        }
        // 回溯的关键
        solution[x][y] = 0

        return false
    }

    return false
}
// 保证一直在迷宫内部
export function isSafe(maze: number[][], x: number, y: number) {
    const n = maze.length

    if (x >= 0 && y >= 0 && x < n && y < n && maze[x][y] !== 0) {
        return true
    }

    return false
}
```
