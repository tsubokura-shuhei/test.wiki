https://datadeliver.net/receiver/file_boxes/f79ef88cf4c44ab6828b863a5d95b1e4/rc/e19b4a75e4ef46f4ad5f4b10c8207fd4


▼---------------------------<style.css>---------------------------▼




*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  background-color: gray;
  height: 100vh;
}

body,
header,
ul,
li,
div {
  display: block;
  max-width: 100%;
  width: 100%;
  margin: 0;
  padding: 0;
  border: 0;
  font-size: 100%;
}

ul,
li {
  list-style: none;
}

button {
  appearance: none;
  border: none;
  background: transparent;
  outline: none;
  border-radius: 0;
  letter-spacing: inherit;
  -webkit-tap-highlight-color: rgba(0, 0, 0, 0);
  cursor: pointer;
}

.header {
  position: relative;
  display: flex;
  justify-content: flex-end;
  padding: 2rem;
  z-index: 999;
  background-color: white;
}

/*変更*/
.toggleButon {
  position: relative;
  width: 60px;
  height: 30px;
  overflow: hidden;
  z-index: 2;
}

.toggleButon > span {
  position: absolute;
  top: 0;
  right: 0;
  left: 0;
  bottom: 0;
  margin: auto;
  display: inline-block;
  width: 100%;
  height: 2px;
}


/* 変更 */
.line-1 {
  transform: translate(0, 0px);
  transition-duration: 0.5s;
}

/* 変更 */
.line-2 {
  transform: translate(0, 0px);
  transition-duration: 0.5s;
}

/* 変更 */
.toggleButon[aria-expanded="true"] > .line-1 {
  transform: translate(0, 0) translateY(-30px);
}

/* 変更 */
.toggleButon[aria-expanded="false"] > .line-2 {
  transform: translate(0, 0) translateY(30px);
}

/* 変更 */
.navigation {
  display: none;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  padding: 5rem 2rem;
  position: fixed;
  top: 0;
  right: 0;
  left: 0;
  height: 100vh;
  background-color: white;
  opacity: 1;
  transition-duration: 0.5s;
}

/* 追加 */
.navigation[aria-hidden="false"] {
  display: flex;
  animation-name: fadein;
  animation-duration: 0.3s;
  animation-timing-function: ease-out;
  animation-fill-mode: forwards;
}

/* 追加 */
.navigation[aria-hidden="true"] {
  display: flex;
  animation-name: fadeout;
  animation-duration: 0.3s;
  animation-timing-function: ease-out;
  animation-fill-mode: forwards;
}

.navigation > ul {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 1rem 0;
}

.navigation[aria-hidden="true"] > ul > li {
  text-align: center;
  animation-name: down;
  animation-duration: 0.3s;
  animation-timing-function: ease-out;
  animation-fill-mode: forwards;
}

.navigation[aria-hidden="false"] > ul > li {
  text-align: center;
  animation-name: top;
  animation-duration: 1s;
  animation-timing-function: ease-out;
  animation-fill-mode: forwards;
}






/* 追加 */
@keyframes fadein {
  0% {
     opacity: 0;
  }
  100% {
     opacity: 1;
  }
}


/* 追加 */
@keyframes fadeout {
  0% {
     opacity: 1;
  }
  100% {
     opacity: 0;
  }
}



/* 追加 */
@keyframes top {
  0% {
    opacity: 0;
    transform: translate(0, 0) translateY(-30px);
  }
  100% {
    opacity: 1;
     transform: translate(0, 0) translateY(0px);
  }
}

/* 追加 */
@keyframes down {
  0% {
    opacity: 1;
     transform: translate(0, 0) translateY(0px);
  }
  100% {
    opacity: 0;
    transform: translate(0, 0) translateY(-30px);
  }
}

▲---------------------------<style.css>---------------------------▲


▼---------------------------<toggleBtn>---------------------------▼

import { FC, MouseEventHandler } from "react";
import "./styles.css";

type Props = {
  open: boolean;
  onClick: MouseEventHandler;
  controls: string;
  label: string;
};

export const ToggleButton: FC<Props> = ({ open, controls, label, onClick }) => {
  return (
    <button
      type="button"
      aria-controls={controls}
      aria-expanded={open}
      aria-label={label}
      onClick={onClick}
      className="toggleButon"
    >
      <span className="line-1">MENU</span>
      <span className="line-2">CLOSE</span>
    </button>
  );
};


▲---------------------------<toggleBtn>---------------------------▲



▼---------------------------<Navigation>---------------------------▼

import { FC } from "react";
import "./styles.css";

type Props = {
  open: boolean;
  id: string;
};

export const Navigation: FC<Props> = ({ open, id }) => {
  return (
    <nav id={id} aria-hidden={!open} className="navigation">
      <ul>
        <li>about</li>
        <li>works</li>
        <li>contact</li>
      </ul>
    </nav>
  );
};


▲---------------------------<Navigation>---------------------------▲

