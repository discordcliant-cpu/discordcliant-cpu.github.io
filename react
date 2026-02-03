javascript:(function(){
  // Check if already running
  if (document.getElementById('reactionTest')) return;
  
  // Firebase configuration
  const FIREBASE_URL = 'https://online-chat-mmc-default-rtdb.firebaseio.com/';
  const LEADERBOARD_KEY = 'reactionLeaderboard';
  
  // Create container
  const container = document.createElement('div');
  container.id = 'reactionTest';
  container.style.cssText = `
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: 999999;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    display: flex;
    gap: 20px;
    align-items: flex-start;
  `;
  
  // Left panel - Test area
  const leftPanel = document.createElement('div');
  leftPanel.style.cssText = `
    display: flex;
    flex-direction: column;
    align-items: center;
  `;
  
  // Best time display
  const bestTimeDisplay = document.createElement('div');
  bestTimeDisplay.id = 'bestTime';
  bestTimeDisplay.style.cssText = `
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 12px 24px;
    border-radius: 12px 12px 0 0;
    text-align: center;
    font-weight: 600;
    font-size: 18px;
    margin-bottom: -1px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    width: 500px;
  `;
  bestTimeDisplay.textContent = '🏆 Personal Best: --';
  leftPanel.appendChild(bestTimeDisplay);
  
  // Anti-spam warning
  const spamWarning = document.createElement('div');
  spamWarning.id = 'spamWarning';
  spamWarning.style.cssText = `
    background: rgba(255, 87, 87, 0.9);
    color: white;
    padding: 8px 16px;
    text-align: center;
    font-size: 14px;
    font-weight: 500;
    width: 500px;
    border-radius: 0 0 12px 12px;
    margin-bottom: 10px;
    opacity: 0;
    transition: opacity 0.3s;
  `;
  spamWarning.textContent = '⚠️ Early clicks will be penalized!';
  leftPanel.appendChild(spamWarning);
  
  // Keyboard hint
  const keyboardHint = document.createElement('div');
  keyboardHint.id = 'keyboardHint';
  keyboardHint.style.cssText = `
    background: rgba(102, 126, 234, 0.8);
    color: white;
    padding: 8px 16px;
    text-align: center;
    font-size: 14px;
    font-weight: 500;
    width: 500px;
    border-radius: 12px;
    margin-bottom: 10px;
  `;
  keyboardHint.textContent = 'Press M or ↑ to click • NO SPAMMING';
  leftPanel.appendChild(keyboardHint);
  
  // Create main test area
  const testArea = document.createElement('div');
  testArea.id = 'testArea';
  testArea.style.cssText = `
    width: 500px;
    height: 600px;
    border-radius: 12px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    position: relative;
    overflow: hidden;
    cursor: pointer;
    user-select: none;
    outline: none;
  `;
  testArea.tabIndex = 0;
  
  // Main display
  const display = document.createElement('div');
  display.id = 'display';
  display.style.cssText = `
    font-size: 72px;
    font-weight: 800;
    color: white;
    text-shadow: 0 4px 20px rgba(0,0,0,0.3);
    transition: all 0.3s ease;
    text-align: center;
    padding: 20px;
  `;
  
  // Penalty display
  const penaltyDisplay = document.createElement('div');
  penaltyDisplay.id = 'penaltyDisplay';
  penaltyDisplay.style.cssText = `
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 120px;
    font-weight: 900;
    color: rgba(255, 0, 0, 0.8);
    opacity: 0;
    transition: opacity 0.5s;
    z-index: 10;
  `;
  
  // Reaction time display
  const result = document.createElement('div');
  result.id = 'result';
  result.style.cssText = `
    font-size: 24px;
    font-weight: 600;
    color: white;
    margin-top: 20px;
    text-shadow: 0 4px 20px rgba(0,0,0,0.3);
    opacity: 0;
    transition: opacity 0.3s;
    position: absolute;
    bottom: 40px;
    text-align: center;
    width: 80%;
  `;
  
  // Close button
  const closeBtn = document.createElement('button');
  closeBtn.innerHTML = '×';
  closeBtn.style.cssText = `
    position: absolute;
    top: 10px;
    right: 10px;
    background: rgba(255,255,255,0.2);
    border: none;
    color: white;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    font-size: 28px;
    cursor: pointer;
    z-index: 100;
    transition: all 0.2s;
    backdrop-filter: blur(10px);
  `;
  closeBtn.onmouseenter = () => closeBtn.style.background = 'rgba(255,255,255,0.3)';
  closeBtn.onmouseleave = () => closeBtn.style.background = 'rgba(255,255,255,0.2)';
  
  testArea.appendChild(penaltyDisplay);
  testArea.appendChild(display);
  testArea.appendChild(result);
  testArea.appendChild(closeBtn);
  leftPanel.appendChild(testArea);
  container.appendChild(leftPanel);
  
  // Right panel - Leaderboard
  const rightPanel = document.createElement('div');
  rightPanel.style.cssText = `
    background: linear-gradient(135deg, #2c3e50 0%, #4a6491 100%);
    width: 350px;
    height: 600px;
    border-radius: 12px;
    padding: 20px;
    color: white;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    display: flex;
    flex-direction: column;
  `;
  
  const leaderboardTitle = document.createElement('div');
  leaderboardTitle.style.cssText = `
    font-size: 24px;
    font-weight: 700;
    text-align: center;
    margin-bottom: 20px;
    background: rgba(255,255,255,0.1);
    padding: 10px;
    border-radius: 8px;
  `;
  leaderboardTitle.innerHTML = '🏆 TOP 8 LEADERBOARD 🏆';
  
  const leaderboardList = document.createElement('div');
  leaderboardList.id = 'leaderboardList';
  leaderboardList.style.cssText = `
    flex: 1;
    overflow-y: auto;
    padding-right: 5px;
  `;
  
  // Cheat mode indicator (hidden by default)
  const cheatIndicator = document.createElement('div');
  cheatIndicator.id = 'cheatIndicator';
  cheatIndicator.style.cssText = `
    background: linear-gradient(135deg, #ff00ff 0%, #00ffff 100%);
    color: white;
    padding: 8px 16px;
    text-align: center;
    font-size: 14px;
    font-weight: 600;
    margin-top: 10px;
    border-radius: 8px;
    opacity: 0;
    transition: opacity 0.3s;
    cursor: pointer;
  `;
  cheatIndicator.textContent = '🎮 CHEAT MODE: Click scores to delete';
  cheatIndicator.onclick = () => {
    if (confirm('Exit cheat mode?')) {
      window.randomevent = false;
      cheatIndicator.style.opacity = '0';
      updateLeaderboardDisplay();
    }
  };
  rightPanel.appendChild(leaderboardTitle);
  rightPanel.appendChild(leaderboardList);
  rightPanel.appendChild(cheatIndicator);
  container.appendChild(rightPanel);
  document.body.appendChild(container);
  
  // Style scrollbar
  const style = document.createElement('style');
  style.textContent = `
    #leaderboardList::-webkit-scrollbar {
      width: 8px;
    }
    #leaderboardList::-webkit-scrollbar-track {
      background: rgba(255,255,255,0.1);
      border-radius: 4px;
    }
    #leaderboardList::-webkit-scrollbar-thumb {
      background: rgba(255,255,255,0.3);
      border-radius: 4px;
    }
  `;
  document.head.appendChild(style);
  
  // Focus the test area for keyboard input
  testArea.focus();
  
  // State management
  let state = 'idle'; // idle, countdown, buffer, ready, result, penalty
  let startTime = 0;
  let timeoutId = null;
  let currentScore = 0;
  let personalBest = localStorage.getItem('rtBestTime') ? parseFloat(localStorage.getItem('rtBestTime')) : Infinity;
  let leaderboardData = [];
  let lastReplacedScore = null; // Track the last score that was kicked off
  
  // Anti-spam variables
  let keyPressCount = 0;
  let keyPressTimer = null;
  let lastKeyPressTime = 0;
  let earlyClickPenalty = 0;
  let spamWarningActive = false;
  
  // Cheat mode variable
  if (typeof window.randomevent === 'undefined') {
    window.randomevent = false;
  }
  
  // Add console watcher for cheat code
  const originalConsoleLog = console.log;
  console.log = function(...args) {
    originalConsoleLog.apply(console, args);
    
    // Check if cheat code was entered
    if (args[0] && args[0].includes('randomevent = true')) {
      setTimeout(() => {
        if (window.randomevent === true) {
          cheatIndicator.style.opacity = '1';
          updateLeaderboardDisplay();
          alert('🎮 CHEAT MODE ACTIVATED!\nYou can now click scores to delete them from the leaderboard.');
        }
      }, 100);
    }
  };
  
  // Also watch for direct assignment
  Object.defineProperty(window, 'randomevent', {
    get() {
      return window._randomevent || false;
    },
    set(value) {
      window._randomevent = value;
      if (value === true) {
        console.log("granted");
        cheatIndicator.style.opacity = '1';
        updateLeaderboardDisplay();
        setTimeout(() => {
          alert('🎮 CHEAT MODE ACTIVATED!\nYou can now click scores to delete them from the leaderboard.');
        }, 100);
      } else {
        cheatIndicator.style.opacity = '0';
        updateLeaderboardDisplay();
      }
    }
  });
  
  // Load leaderboard
  loadLeaderboard();
  
  // Initialize
  resetToIdle();
  
  // Load leaderboard from Firebase
  async function loadLeaderboard() {
    try {
      const response = await fetch(`${FIREBASE_URL}/${LEADERBOARD_KEY}.json`);
      const data = await response.json();
      leaderboardData = data ? Object.values(data).sort((a, b) => a.time - b.time) : [];
      updateLeaderboardDisplay();
    } catch (error) {
      console.error('Error loading leaderboard:', error);
      leaderboardList.innerHTML = '<div style="text-align: center; padding: 20px;">Failed to load leaderboard</div>';
    }
  }
  
  // Save to leaderboard
  async function saveToLeaderboard(username, time) {
    try {
      // Check what score is being replaced (if any)
      if (leaderboardData.length >= 8) {
        const worstScore = leaderboardData[7];
        lastReplacedScore = { name: worstScore.name, time: worstScore.time };
      }
      
      // Add new score
      leaderboardData.push({ name: username, time: time });
      
      // Sort and keep top 8
      leaderboardData.sort((a, b) => a.time - b.time);
      leaderboardData = leaderboardData.slice(0, 8);
      
      // Convert to object for Firebase
      const leaderboardObj = {};
      leaderboardData.forEach((entry, index) => {
        leaderboardObj[`entry${index}`] = entry;
      });
      
      // Save to Firebase
      await fetch(`${FIREBASE_URL}/${LEADERBOARD_KEY}.json`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(leaderboardObj)
      });
      
      updateLeaderboardDisplay();
      
      // Show who you replaced (if anyone)
      if (lastReplacedScore) {
        setTimeout(() => {
          alert(`🏆 NEW TOP 8 SCORE! 🏆\n\nYou beat ${lastReplacedScore.name} (${lastReplacedScore.time}ms) and took their spot on the leaderboard!`);
        }, 500);
      }
      
      lastReplacedScore = null; // Reset
      
    } catch (error) {
      console.error('Error saving to leaderboard:', error);
    }
  }
  
  // Delete from leaderboard (defined in global scope to be accessible from onclick)
  window.deleteFromLeaderboard = async function(index) {
    if (!window.randomevent) return;
    
    if (confirm(`Delete ${leaderboardData[index].name}'s score of ${leaderboardData[index].time}ms?`)) {
      try {
        leaderboardData.splice(index, 1);
        
        // Convert to object for Firebase
        const leaderboardObj = {};
        leaderboardData.forEach((entry, idx) => {
          leaderboardObj[`entry${idx}`] = entry;
        });
        
        // Save to Firebase
        await fetch(`${FIREBASE_URL}/${LEADERBOARD_KEY}.json`, {
          method: 'PUT',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(leaderboardObj)
        });
        
        updateLeaderboardDisplay();
      } catch (error) {
        console.error('Error deleting from leaderboard:', error);
      }
    }
  };
  
  // Update leaderboard display
  function updateLeaderboardDisplay() {
    if (!leaderboardData.length) {
      leaderboardList.innerHTML = '<div style="text-align: center; padding: 20px;">No scores yet!</div>';
      return;
    }
    
    let html = '';
    const colors = ['#ffd700', '#c0c0c0', '#cd7f32', '#4a90e2', '#4a90e2', '#4a90e2', '#4a90e2', '#4a90e2'];
    
    leaderboardData.forEach((entry, index) => {
      const medal = index === 0 ? '🥇' : index === 1 ? '🥈' : index === 2 ? '🥉' : `${index + 1}.`;
      const timeColor = entry.time <= 100 ? '#ff00ff' : 
                       entry.time <= 150 ? '#00ff00' : 
                       entry.time <= 200 ? '#4a90e2' : '#ffffff';
      
      html += `
        <div style="
          background: rgba(255,255,255,${0.05 + index * 0.05});
          margin: 8px 0;
          padding: 12px 16px;
          border-radius: 8px;
          display: flex;
          justify-content: space-between;
          align-items: center;
          border-left: 4px solid ${colors[index]};
          animation: fadeIn 0.3s ease ${index * 0.05}s both;
          ${window.randomevent ? 'cursor: pointer; transition: all 0.2s;' : ''}
        " ${window.randomevent ? `onclick="deleteFromLeaderboard(${index})"` : ''} 
           ${window.randomevent ? `onmouseenter="this.style.background='rgba(255, 0, 0, 0.2)'; this.style.transform='scale(1.02)'"` : ''}
           ${window.randomevent ? `onmouseleave="this.style.background='rgba(255,255,255,${0.05 + index * 0.05})'; this.style.transform='scale(1)'"` : ''}>
          <div style="display: flex; align-items: center; gap: 10px;">
            <span style="font-size: 20px; font-weight: 700;">${medal}</span>
            <span style="font-size: 18px; font-weight: 600;">${entry.name}</span>
          </div>
          <div style="display: flex; align-items: center; gap: 10px;">
            <span style="font-size: 18px; font-weight: 700; color: ${timeColor};">${entry.time}ms</span>
            ${window.randomevent ? '<span style="color: #ff0000; font-size: 20px; opacity: 0.5;">❌</span>' : ''}
          </div>
        </div>
      `;
    });
    
    leaderboardList.innerHTML = html;
  }
  
  // Pulse animation for idle state
  function pulseAnimation() {
    if (state !== 'idle' && state !== 'result') return;
    const scale = 1 + 0.02 * Math.sin(Date.now() / 500);
    display.style.transform = `scale(${scale})`;
    requestAnimationFrame(pulseAnimation);
  }
  pulseAnimation();
  
  function resetToIdle() {
    state = 'idle';
    testArea.style.background = 'linear-gradient(135deg, #ff416c 0%, #ff4b2b 100%)';
    display.textContent = 'Ready?';
    display.style.fontSize = '72px';
    display.style.color = 'white';
    display.style.opacity = '1';
    display.style.transform = 'scale(1)';
    result.style.opacity = '0';
    penaltyDisplay.style.opacity = '0';
    testArea.style.boxShadow = '0 20px 60px rgba(0,0,0,0.3)';
    keyboardHint.textContent = 'Press M or ↑ to click • NO SPAMMING';
    
    // Reset anti-spam tracking
    keyPressCount = 0;
    earlyClickPenalty = 0;
    lastKeyPressTime = 0;
    if (keyPressTimer) clearTimeout(keyPressTimer);
    
    if (personalBest !== Infinity) {
      bestTimeDisplay.textContent = `🏆 Personal Best: ${personalBest}ms`;
    }
  }
  
  function startTest() {
    if (state !== 'idle') return;
    
    state = 'countdown';
    display.style.fontSize = '100px';
    display.style.transform = 'scale(1)';
    keyboardHint.textContent = 'Wait for green... • No early clicks!';
    spamWarning.style.opacity = '1';
    
    // Countdown 3, 2, 1
    let count = 3;
    display.textContent = count;
    
    function countdownStep() {
      if (count > 1) {
        count--;
        display.textContent = count;
        display.style.transform = 'scale(1.3)';
        setTimeout(() => display.style.transform = 'scale(1)', 200);
        setTimeout(countdownStep, 1000);
      } else {
        // Show "GO!" briefly
        display.textContent = 'GO!';
        display.style.transform = 'scale(1.5)';
        
        // After GO!, show purple buffer
        setTimeout(() => {
          state = 'buffer';
          testArea.style.background = 'linear-gradient(135deg, #9b5de5 0%, #f15bb5 100%)';
          display.textContent = 'Wait...';
          display.style.fontSize = '64px';
          display.style.transform = 'scale(1)';
          
          // Random buffer time between 0.5 and 1 second
          const bufferTime = 500 + Math.random() * 500;
          
          timeoutId = setTimeout(() => {
            if (state !== 'buffer') return;
            
            state = 'ready';
            testArea.style.background = 'linear-gradient(135deg, #00b09b 0%, #96c93d 100%)';
            display.textContent = 'CLICK!';
            display.style.fontSize = '72px';
            startTime = Date.now();
            
            testArea.style.boxShadow = '0 20px 60px rgba(0,180,155,0.4)';
            keyboardHint.textContent = 'Press M or ↑ or click now!';
            
            bounceAnimation();
          }, bufferTime);
        }, 500);
      }
    }
    
    setTimeout(countdownStep, 1000);
  }
  
  function bounceAnimation() {
    if (state !== 'ready') return;
    const scale = 1 + 0.05 * Math.sin(Date.now() / 150);
    display.style.transform = `scale(${scale})`;
    requestAnimationFrame(bounceAnimation);
  }
  
  // Handle early clicks (during countdown or buffer)
  function handleEarlyClick() {
    if (state === 'countdown' || state === 'buffer') {
      state = 'penalty';
      clearTimeout(timeoutId);
      
      // Show penalty
      penaltyDisplay.textContent = 'TOO EARLY!';
      penaltyDisplay.style.opacity = '1';
      display.style.opacity = '0.3';
      
      // Red flash effect
      testArea.style.background = 'linear-gradient(135deg, #ff0000 0%, #8b0000 100%)';
      testArea.style.boxShadow = '0 20px 60px rgba(255,0,0,0.4)';
      keyboardHint.textContent = 'You clicked too early! Wait for green.';
      
      // Apply time penalty
      earlyClickPenalty += 1000; // Add 1000ms penalty
      
      // Reset after 1.5 seconds
      timeoutId = setTimeout(() => {
        resetToIdle();
        spamWarning.style.opacity = '0';
      }, 1500);
      
      return true;
    }
    return false;
  }
  
  function showResult(reactionTime) {
    state = 'result';
    clearTimeout(timeoutId);
    currentScore = reactionTime;
    
    // Apply penalty if any
    const finalTime = reactionTime + earlyClickPenalty;
    
    // Update personal best
    if (reactionTime < personalBest && earlyClickPenalty === 0) {
      personalBest = reactionTime;
      localStorage.setItem('rtBestTime', personalBest);
      bestTimeDisplay.textContent = `🏆 Personal Best: ${personalBest}ms`;
      bestTimeDisplay.style.background = 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)';
      setTimeout(() => {
        bestTimeDisplay.style.background = 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)';
      }, 1000);
    }
    
    // Determine rating
    let rating = '';
    let ratingColor = '';
    let displayTime = earlyClickPenalty > 0 ? `${reactionTime}ms + ${earlyClickPenalty}ms penalty = ${finalTime}ms` : `${reactionTime}ms`;
    
    if (earlyClickPenalty > 0) {
      rating = 'PENALTY: Clicked too early!';
      ratingColor = '#ff4757';
    } else if (finalTime > 500) {
      rating = 'Your reaction time is BAD';
      ratingColor = '#ff4757';
    } else if (finalTime > 300) {
      rating = 'Decent Reaction Time';
      ratingColor = '#ffa502';
    } else if (finalTime > 200) {
      rating = 'Good Reaction Time!';
      ratingColor = '#2ed573';
    } else if (finalTime > 100) {
      rating = 'Godly Reaction Time!';
      ratingColor = '#3742fa';
    } else {
      rating = 'Hacker Reaction Time! 👑';
      ratingColor = '#ff00ff';
    }
    
    display.textContent = displayTime;
    display.style.fontSize = earlyClickPenalty > 0 ? '48px' : '64px';
    display.style.color = ratingColor;
    result.textContent = rating;
    result.style.color = ratingColor;
    result.style.opacity = '1';
    keyboardHint.textContent = earlyClickPenalty > 0 ? 'Wait for green next time!' : 'Press any key or click to try again';
    spamWarning.style.opacity = '0';
    
    // Check if score qualifies for leaderboard (no penalty)
    if (earlyClickPenalty === 0) {
      // Check if leaderboard is not full OR if time beats the worst time
      if (leaderboardData.length < 8 || reactionTime < leaderboardData[leaderboardData.length - 1]?.time) {
        // Add celebration for good times
        if (reactionTime <= 200) {
          createConfetti();
        }
        
        setTimeout(() => promptForUsername(reactionTime), 1000);
      }
    }
    
    // Reset after 5 seconds
    timeoutId = setTimeout(() => {
      resetToIdle();
    }, 5000);
  }
  
  function promptForUsername(reactionTime) {
    // Check again to make sure we still qualify (in case leaderboard changed)
    if (leaderboardData.length >= 8 && reactionTime >= leaderboardData[leaderboardData.length - 1]?.time) {
      return; // No longer qualifies
    }
    
    let username = '';
    while (!username || username.length > 9 || username.length < 1) {
      username = prompt(`🎉 TOP 8 QUALIFIER! 🎉\n\nYour time of ${reactionTime}ms made it to the Top 8!\nYou beat ${leaderboardData.length >= 8 ? leaderboardData[7].name + ' (' + leaderboardData[7].time + 'ms)' : 'an empty spot'}!\n\nEnter your username (1-9 letters/numbers):`, 'Player');
      if (username === null) return; // User cancelled
      if (!/^[a-zA-Z0-9]{1,9}$/.test(username)) {
        alert('Username must be 1-9 letters or numbers only!');
        username = '';
      }
    }
    
    saveToLeaderboard(username, reactionTime);
  }
  
  function createConfetti() {
    const colors = ['#ffd32a', '#ff3838', '#32ff7e', '#18dcff', '#7d5fff'];
    
    for (let i = 0; i < 50; i++) {
      setTimeout(() => {
        const confetti = document.createElement('div');
        const color = colors[Math.floor(Math.random() * colors.length)];
        confetti.style.cssText = `
          position: absolute;
          width: ${8 + Math.random() * 8}px;
          height: ${8 + Math.random() * 8}px;
          background: ${color};
          border-radius: ${Math.random() > 0.5 ? '50%' : '2px'};
          top: -20px;
          left: ${Math.random() * 100}%;
          animation: confettiFall ${1 + Math.random()}s linear forwards;
          z-index: 1;
        `;
        testArea.appendChild(confetti);
        setTimeout(() => confetti.remove(), 2000);
      }, i * 30);
    }
    
    if (!document.getElementById('confettiStyle')) {
      const style = document.createElement('style');
      style.id = 'confettiStyle';
      style.textContent = `
        @keyframes confettiFall {
          0% { 
            transform: translateY(0) rotate(0deg); 
            opacity: 1; 
          }
          100% { 
            transform: translateY(650px) rotate(${360 + Math.random() * 360}deg); 
            opacity: 0; 
          }
        }
        @keyframes fadeIn {
          from { opacity: 0; transform: translateY(10px); }
          to { opacity: 1; transform: translateY(0); }
        }
      `;
      document.head.appendChild(style);
    }
  }
  
  // Anti-spam keyboard tracking - SIMPLIFIED
  function trackKeyPress() {
    const now = Date.now();
    
    // Reset counter if more than 2 seconds passed
    if (now - lastKeyPressTime > 2000) {
      keyPressCount = 0;
    }
    
    keyPressCount++;
    lastKeyPressTime = now;
    
    // If user presses too fast (more than 5 times in 1 second), show warning
    if (keyPressCount >= 5 && !spamWarningActive && state === 'idle') {
      spamWarningActive = true;
      keyboardHint.style.background = 'rgba(255, 87, 87, 0.8)';
      keyboardHint.textContent = '⚠️ Slow down! Spamming will be penalized!';
      
      setTimeout(() => {
        spamWarningActive = false;
        keyboardHint.style.background = 'rgba(102, 126, 234, 0.8)';
        keyboardHint.textContent = 'Press M or ↑ to start • NO SPAMMING';
      }, 2000);
    }
    
    // Clear the timer
    if (keyPressTimer) clearTimeout(keyPressTimer);
    
    // Reset key count after 2 seconds
    keyPressTimer = setTimeout(() => {
      keyPressCount = 0;
    }, 2000);
  }
  
  // Handle keyboard input - SIMPLIFIED AND FIXED
  function handleKeyDown(e) {
    // Ignore if not M or Up arrow
    if (!(e.key.toLowerCase() === 'm' || e.key === 'ArrowUp')) {
      return;
    }
    
    // Track for anti-spam
    trackKeyPress();
    
    // Prevent default to avoid any browser shortcuts
    e.preventDefault();
    
    // Handle based on current state
    switch(state) {
      case 'idle':
        // Start the test
        handleAction();
        break;
        
      case 'ready':
        // Record reaction time when screen is green
        handleAction();
        break;
        
      case 'countdown':
      case 'buffer':
        // Early click penalty
        handleEarlyClick();
        break;
        
      case 'result':
        // Reset the test
        clearTimeout(timeoutId);
        resetToIdle();
        break;
    }
  }
  
  // Handle mouse click
  function handleAction() {
    // Check for early clicks (during countdown or buffer)
    if (handleEarlyClick()) {
      return;
    }
    
    switch(state) {
      case 'idle':
        startTest();
        break;
      case 'ready':
        const reactionTime = Date.now() - startTime;
        showResult(reactionTime);
        break;
      case 'result':
        clearTimeout(timeoutId);
        resetToIdle();
        break;
    }
  }
  
  // Add event listeners
  testArea.onclick = handleAction;
  document.addEventListener('keydown', handleKeyDown);
  
  closeBtn.onclick = () => {
    clearTimeout(timeoutId);
    document.removeEventListener('keydown', handleKeyDown);
    container.remove();
  };
  
  // Add hover effect
  testArea.onmouseenter = () => {
    if (state === 'idle' || state === 'result') {
      testArea.style.transform = 'translateY(-5px)';
      testArea.style.boxShadow = '0 30px 80px rgba(255,65,108,0.4)';
    } else if (state === 'ready') {
      testArea.style.transform = 'translateY(-5px)';
      testArea.style.boxShadow = '0 30px 80px rgba(0,180,155,0.6)';
    } else if (state === 'buffer') {
      testArea.style.transform = 'translateY(-5px)';
      testArea.style.boxShadow = '0 30px 80px rgba(155,93,229,0.4)';
    }
  };
  
  testArea.onmouseleave = () => {
    testArea.style.transform = 'translateY(0)';
    if (state === 'idle' || state === 'result') {
      testArea.style.boxShadow = '0 20px 60px rgba(0,0,0,0.3)';
    } else if (state === 'ready') {
      testArea.style.boxShadow = '0 20px 60px rgba(0,180,155,0.4)';
    } else if (state === 'buffer') {
      testArea.style.boxShadow = '0 20px 60px rgba(155,93,229,0.4)';
    }
  };
})();
