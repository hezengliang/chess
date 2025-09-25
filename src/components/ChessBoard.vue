<template>
  <div class="chess-game">
    <div class="game-info">
      <div v-if="gameOver" class="game-result">
        🎉 {{ winner === 'red' ? '红方' : '黑方' }}获胜！
      </div>
      <div v-else>
        <div class="turn-info">{{ currentPlayer === 'red' ? '红方' : '黑方' }}走棋</div>
        <div class="start-info">本局{{ gameStartPlayer === 'red' ? '红方' : '黑方' }}先行</div>
      </div>
      <button @click="resetGame" class="reset-btn">重新开始</button>
    </div>
    
    <div class="chess-board" @dragover.prevent @drop="handleDrop">
      <!-- 棋盘背景线条 -->
      <svg class="board-lines" width="450" height="500" viewBox="0 0 450 500">
        <!-- 横线 -->
        <line v-for="i in 10" :key="'h'+i" x1="25" :y1="(i-1)*50+25" x2="425" :y2="(i-1)*50+25" stroke="#8B4513" stroke-width="2"/>
        <!-- 竖线 -->
        <line v-for="i in 9" :key="'v'+i" :x1="(i-1)*50+25" y1="25" :x2="(i-1)*50+25" y2="225" stroke="#8B4513" stroke-width="2"/>
        <line v-for="i in 9" :key="'v2'+i" :x1="(i-1)*50+25" y1="275" :x2="(i-1)*50+25" y2="475" stroke="#8B4513" stroke-width="2"/>
        <!-- 九宫格对角线 -->
        <line x1="175" y1="25" x2="275" y2="125" stroke="#8B4513" stroke-width="2"/>
        <line x1="275" y1="25" x2="175" y2="125" stroke="#8B4513" stroke-width="2"/>
        <line x1="175" y1="375" x2="275" y2="475" stroke="#8B4513" stroke-width="2"/>
        <line x1="275" y1="375" x2="175" y2="475" stroke="#8B4513" stroke-width="2"/>
        <!-- 楚河汉界 -->
        <text x="125" y="260" font-size="20" fill="#8B4513" font-weight="bold">楚河</text>
        <text x="275" y="260" font-size="20" fill="#8B4513" font-weight="bold">汉界</text>
      </svg>
      
      <!-- 棋子 -->
      <div 
        v-for="(row, rowIndex) in board" 
        :key="rowIndex"
        class="board-row"
      >
        <div 
          v-for="(piece, colIndex) in row" 
          :key="colIndex"
          class="intersection"
          :class="{ 
            'selected': selectedPos && selectedPos.row === rowIndex && selectedPos.col === colIndex,
            'has-piece': piece,
            'drag-over': dragOverPos && dragOverPos.row === rowIndex && dragOverPos.col === colIndex,
            'valid-move': isValidMoveTarget(rowIndex, colIndex)
          }"
          :style="{
            left: (colIndex * 50 + 25) + 'px',
            top: (rowIndex * 50 + 25) + 'px'
          }"
          @click="handleCellClick(rowIndex, colIndex)"
          @dragenter="handleDragEnter(rowIndex, colIndex)"
          @dragleave="handleDragLeave"
        >
          <div 
            v-if="piece" 
            class="chess-piece" 
            :class="[piece.color, { 'moving': isMoving }]"
            draggable="true"
            @dragstart="handleDragStart($event, rowIndex, colIndex)"
            @dragend="handleDragEnd"
          >
            {{ piece.name }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ChessBoard',
  data() {
    return {
      currentPlayer: 'red',
      selectedPos: null,
      draggedPiece: null,
      dragOverPos: null,
      gameStartPlayer: 'red', // 记录本局开始方
      isMoving: false,
      gameOver: false,
      winner: null,
      board: this.initBoard()
    }
  },
  methods: {
    initBoard() {
      const board = Array(10).fill(null).map(() => Array(9).fill(null));
      
      // 黑方棋子 (上方)
      board[0][0] = { name: '車', color: 'black', type: 'rook' };
      board[0][1] = { name: '馬', color: 'black', type: 'horse' };
      board[0][2] = { name: '象', color: 'black', type: 'elephant' };
      board[0][3] = { name: '士', color: 'black', type: 'guard' };
      board[0][4] = { name: '將', color: 'black', type: 'king' };
      board[0][5] = { name: '士', color: 'black', type: 'guard' };
      board[0][6] = { name: '象', color: 'black', type: 'elephant' };
      board[0][7] = { name: '馬', color: 'black', type: 'horse' };
      board[0][8] = { name: '車', color: 'black', type: 'rook' };
      
      board[2][1] = { name: '砲', color: 'black', type: 'cannon' };
      board[2][7] = { name: '砲', color: 'black', type: 'cannon' };
      
      for (let i = 0; i < 9; i += 2) {
        board[3][i] = { name: '卒', color: 'black', type: 'pawn' };
      }
      
      // 红方棋子 (下方)
      board[9][0] = { name: '車', color: 'red', type: 'rook' };
      board[9][1] = { name: '馬', color: 'red', type: 'horse' };
      board[9][2] = { name: '相', color: 'red', type: 'elephant' };
      board[9][3] = { name: '仕', color: 'red', type: 'guard' };
      board[9][4] = { name: '帥', color: 'red', type: 'king' };
      board[9][5] = { name: '仕', color: 'red', type: 'guard' };
      board[9][6] = { name: '相', color: 'red', type: 'elephant' };
      board[9][7] = { name: '馬', color: 'red', type: 'horse' };
      board[9][8] = { name: '車', color: 'red', type: 'rook' };
      
      board[7][1] = { name: '炮', color: 'red', type: 'cannon' };
      board[7][7] = { name: '炮', color: 'red', type: 'cannon' };
      
      for (let i = 0; i < 9; i += 2) {
        board[6][i] = { name: '兵', color: 'red', type: 'pawn' };
      }
      
      return board;
    },
    
    handleCellClick(row, col) {
      if (this.gameOver) return;
      
      if (!this.selectedPos) {
        const piece = this.board[row][col];
        if (piece && piece.color === this.currentPlayer) {
          this.selectedPos = { row, col };
        }
      } else {
        if (this.selectedPos.row === row && this.selectedPos.col === col) {
          this.selectedPos = null;
        } else if (this.isValidMove(this.selectedPos, { row, col })) {
          this.movePiece(this.selectedPos, { row, col });
          this.selectedPos = null;
          setTimeout(() => {
            if (!this.gameOver) {
              this.currentPlayer = this.currentPlayer === 'red' ? 'black' : 'red';
            }
          }, 200);
        } else {
          this.selectedPos = null;
        }
      }
    },
    
    isValidMove(from, to) {
      const piece = this.board[from.row][from.col];
      const target = this.board[to.row][to.col];
      
      if (target && target.color === piece.color) {
        return false;
      }
      
      return this.validatePieceMove(piece, from, to);
    },
    
    validatePieceMove(piece, from, to) {
      const rowDiff = Math.abs(to.row - from.row);
      const colDiff = Math.abs(to.col - from.col);
      
      switch (piece.type) {
        case 'pawn':
          return this.validatePawnMove(piece, from, to);
        case 'rook':
          return (rowDiff === 0 || colDiff === 0) && this.isPathClear(from, to);
        case 'horse':
          return this.validateHorseMove(from, to);
        case 'elephant':
          return this.validateElephantMove(piece, from, to);
        case 'guard':
          return this.validateGuardMove(piece, from, to);
        case 'king':
          return this.validateKingMove(piece, from, to);
        case 'cannon':
          return this.validateCannonMove(from, to);
        default:
          return false;
      }
    },
    
    validatePawnMove(piece, from, to) {
      const forward = piece.color === 'red' ? -1 : 1;
      const rowDiff = to.row - from.row;
      const colDiff = Math.abs(to.col - from.col);
      
      // 判断是否过河
      const crossedRiver = piece.color === 'red' ? from.row <= 4 : from.row >= 5;
      
      if (!crossedRiver) {
        // 未过河只能向前
        return rowDiff === forward && colDiff === 0;
      } else {
        // 过河后可向前或横移
        return (rowDiff === forward && colDiff === 0) || (rowDiff === 0 && colDiff === 1);
      }
    },
    
    validateHorseMove(from, to) {
      const rowDiff = Math.abs(to.row - from.row);
      const colDiff = Math.abs(to.col - from.col);
      
      if (!((rowDiff === 2 && colDiff === 1) || (rowDiff === 1 && colDiff === 2))) {
        return false;
      }
      
      let blockRow = from.row;
      let blockCol = from.col;
      
      if (rowDiff === 2) {
        blockRow += to.row > from.row ? 1 : -1;
      } else {
        blockCol += to.col > from.col ? 1 : -1;
      }
      
      return !this.board[blockRow][blockCol];
    },
    
    validateElephantMove(piece, from, to) {
      const rowDiff = Math.abs(to.row - from.row);
      const colDiff = Math.abs(to.col - from.col);
      
      if (rowDiff !== 2 || colDiff !== 2) return false;
      
      const isRed = piece.color === 'red';
      if ((isRed && to.row < 5) || (!isRed && to.row > 4)) return false;
      
      const eyeRow = from.row + (to.row - from.row) / 2;
      const eyeCol = from.col + (to.col - from.col) / 2;
      return !this.board[eyeRow][eyeCol];
    },
    
    validateGuardMove(piece, from, to) {
      const rowDiff = Math.abs(to.row - from.row);
      const colDiff = Math.abs(to.col - from.col);
      
      if (rowDiff !== 1 || colDiff !== 1) return false;
      
      const isRed = piece.color === 'red';
      const inPalace = isRed ? 
        (to.row >= 7 && to.row <= 9 && to.col >= 3 && to.col <= 5) :
        (to.row >= 0 && to.row <= 2 && to.col >= 3 && to.col <= 5);
      
      return inPalace;
    },
    
    validateKingMove(piece, from, to) {
      const rowDiff = Math.abs(to.row - from.row);
      const colDiff = Math.abs(to.col - from.col);
      
      if ((rowDiff === 1 && colDiff === 0) || (rowDiff === 0 && colDiff === 1)) {
        const isRed = piece.color === 'red';
        const inPalace = isRed ? 
          (to.row >= 7 && to.row <= 9 && to.col >= 3 && to.col <= 5) :
          (to.row >= 0 && to.row <= 2 && to.col >= 3 && to.col <= 5);
        
        return inPalace;
      }
      
      return false;
    },
    
    validateCannonMove(from, to) {
      if (from.row !== to.row && from.col !== to.col) return false;
      
      const target = this.board[to.row][to.col];
      const piecesBetween = this.countPiecesBetween(from, to);
      
      return target ? piecesBetween === 1 : piecesBetween === 0;
    },
    
    isPathClear(from, to) {
      return this.countPiecesBetween(from, to) === 0;
    },
    
    countPiecesBetween(from, to) {
      let count = 0;
      const rowStep = to.row === from.row ? 0 : (to.row > from.row ? 1 : -1);
      const colStep = to.col === from.col ? 0 : (to.col > from.col ? 1 : -1);
      
      let currentRow = from.row + rowStep;
      let currentCol = from.col + colStep;
      
      while (currentRow !== to.row || currentCol !== to.col) {
        if (this.board[currentRow][currentCol]) {
          count++;
        }
        currentRow += rowStep;
        currentCol += colStep;
      }
      
      return count;
    },
    
    movePiece(from, to) {
      this.isMoving = true;
      const capturedPiece = this.board[to.row][to.col];
      
      setTimeout(() => {
        this.board[to.row][to.col] = this.board[from.row][from.col];
        this.board[from.row][from.col] = null;
        this.isMoving = false;
        
        // 检查是否吃掉了将/帅
        if (capturedPiece && capturedPiece.type === 'king') {
          this.gameOver = true;
          this.winner = this.currentPlayer;
        }
      }, 200);
    },
    
    resetGame() {
      // 交替开局方
      this.gameStartPlayer = this.gameStartPlayer === 'red' ? 'black' : 'red';
      this.currentPlayer = this.gameStartPlayer;
      this.board = this.initBoard();
      this.selectedPos = null;
      this.draggedPiece = null;
      this.dragOverPos = null;
      this.gameOver = false;
      this.winner = null;
    },

    // 拖拽相关方法
    handleDragStart(event, row, col) {
      if (this.gameOver) {
        event.preventDefault();
        return;
      }
      
      const piece = this.board[row][col];
      if (piece && piece.color === this.currentPlayer) {
        this.draggedPiece = { row, col };
        event.dataTransfer.effectAllowed = 'move';
      } else {
        event.preventDefault();
      }
    },

    handleDragEnd() {
      this.draggedPiece = null;
      this.dragOverPos = null;
    },

    handleDragEnter(row, col) {
      if (this.draggedPiece) {
        this.dragOverPos = { row, col };
      }
    },

    handleDragLeave() {
      this.dragOverPos = null;
    },

    handleDrop(event) {
      event.preventDefault();
      if (this.draggedPiece && this.dragOverPos) {
        const from = this.draggedPiece;
        const to = this.dragOverPos;
        
        if (this.isValidMove(from, to)) {
          this.movePiece(from, to);
          setTimeout(() => {
            if (!this.gameOver) {
              this.currentPlayer = this.currentPlayer === 'red' ? 'black' : 'red';
            }
          }, 200);
        }
      }
      this.draggedPiece = null;
      this.dragOverPos = null;
    },

    isValidMoveTarget(row, col) {
      if (!this.selectedPos) return false;
      return this.isValidMove(this.selectedPos, { row, col });
    }
  }
}
</script>

<style scoped>
.chess-game {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  padding: 20px;
}

.game-info {
  display: flex;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}

.turn-info, .start-info {
  font-size: 16px;
  font-weight: bold;
  color: #333;
}

.game-result {
  font-size: 20px;
  font-weight: bold;
  color: #ff6b35;
  animation: celebration 1s ease-in-out infinite alternate;
}

@keyframes celebration {
  0% { transform: scale(1); }
  100% { transform: scale(1.05); }
}

.reset-btn {
  padding: 8px 16px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.reset-btn:hover {
  background: #45a049;
}

.chess-board {
  position: relative;
  width: 450px;
  height: 500px;
  background: #DEB887;
  border: 3px solid #8B4513;
}

.board-lines {
  position: absolute;
  top: 0;
  left: 0;
}

.board-row {
  display: contents;
}

.intersection {
  position: absolute;
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  transition: all 0.2s ease;
}

.intersection:hover {
  background: rgba(255, 255, 0, 0.3);
}

.intersection.selected {
  background: rgba(0, 255, 0, 0.5);
  animation: pulse 1s infinite;
}

.intersection.drag-over {
  background: rgba(0, 0, 255, 0.3);
}

.intersection.valid-move {
  background: rgba(255, 165, 0, 0.4);
}

@keyframes pulse {
  0%, 100% { transform: translate(-50%, -50%) scale(1); }
  50% { transform: translate(-50%, -50%) scale(1.1); }
}

.chess-piece {
  font-size: 24px;
  font-weight: bold;
  user-select: none;
  width: 45px;
  height: 45px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 3px solid;
  box-shadow: 0 3px 6px rgba(0,0,0,0.3);
  cursor: grab;
  transition: all 0.2s ease;
}

.chess-piece:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 8px rgba(0,0,0,0.4);
}

.chess-piece:active {
  cursor: grabbing;
}

.chess-piece.moving {
  animation: moveAnimation 0.2s ease;
}

@keyframes moveAnimation {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

.chess-piece.red {
  color: #DC143C;
  background: #FFE4E1;
  border-color: #DC143C;
}

.chess-piece.black {
  color: #000;
  background: #F5F5F5;
  border-color: #000;
}
</style>
